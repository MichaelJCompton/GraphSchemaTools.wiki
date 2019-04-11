# GraphSchema.io

GraphSchema.io is a cloud service that hosts both [Dgraph](https://github.com/dgraph-io/dgraph) and [GraphSchema](https://github.com/MichaelJCompton/GraphSchemaTools) instances.  

You can trust that GraphSchema.io supports the products it hosts because it's built using Dgraph and GraphSchema :-)

**It takes just one GraphQL mutation to spin up a Dgraph instance**.  Check out how simple it is in the [[Quickstart]] guide, or read through below for all the details.

## Automation First

GraphSchema.io is built to support automation.  It's mostly intended to be used from automated deployment pipelines and automated testing infrastructure, where you'd deploy, manage, backup, restore and destroy Dgraph or GraphSchema instances as part of an automated pipeline.  So you can automate Dgraph and GraphSchema for your development, testing and production infrastructure. But there's of course nothing to stop you managing pet instances as well - and there's a Web-UI coming with the beta release (expected in May), but for now it's all about automation.

### Automation Example

I'm the first customer of GraphSchema.io.

I've previously contributed a [C# client library](https://github.com/MichaelJCompton/Dgraph-dotnet) to the Dgraph community.  Recently, I've been improving it.  As part of it's automated end-to-end testing, it runs a suite of tests against a live Dgraph instance.  In my cloud build pipelines (and my local development) that works by requesting GraphSchema.io to deploy a Dgraph instance, running the end-to-end testing against that cloud-hosted instance, and then tearing down the instance.

There's no prizes for guessing how I automate the testing of GraphSchema (which needs Dgraph instances), or how I plan to automate performances tests, etc for GraphSchema (which will need to deploy Dgraph+GraphSchema).

As well as automated testing, you could imagine doing a similar thing in a deployment pipeline to spin up your Dgraph or GraphSchema infrastructure.

## It's an Alpha

Currently GraphSchema.io is in alpha testing with a small group accessing it to get free instances.  Cause it's an alpha, don't expect these instances to be high spec.  There's also no uptime or service level promises being made. The alpha isn't a performance test, it's about me getting to understand what features are needed, and about the alpha customers getting some free instances in return :-)

Once I feel that the alpha customers are happy with what's on offer, it'll move into a wider beta release with service tiers that'll offer higher spec machines, SSD, etc.

*...no seriously, I said alpha.  I can't guarantee that a development improvement won't cause me to blow away your instance - that doesn't really happen though, cause a redeployment of GraphSchema.io doesn't touch running instances, but still: it's not production, don't store  important data here, etc., etc.*

## Using GraphSchema.io

GraphSchema.io splits your infrastructure into environments.  That might typically be development, testing and production environments, but could be environments per project, or however you wish.  You can deploy multiple instances per environment.

As a customer, you provision your environments and set limits on your spend per environment.  For example, you might provision a cheap environment that only allows basic instances for your development environment, an environment that allows lots of medium level instances for an automated and user testing environment, and the best possible for production. 

In this alpha test, your playing the role of a customer who's just starting out with GraphSchema.io, so you've provisioned one of the cheapest possible environments, that allows you to spin up at most two concurrent, basic spec Dgraph instances.  You've called this environment "Test".  You can spin up and tearn down as many instances as you like, but just two running at once.

I've limited the part of the API you can access, so you can't manage your environments, change your customer data, etc.  (let me know if that doesn't work for you and I can leak you some extra capabilities)

### How to Deploy a Dgraph Instance

GraphSchema.io hosts a GraphQL endpoint at https://graphschema.io/api/graphql.  Once you're a customer and have API keys, you can query the GraphQL schema from there and manage your infrastructure.

For example, you can find your "Test" environment with the GraphQL query.

```
query queryEnvironments {
  queryEnvironment {
    id
    createdAt
    name
  }
}
```

To run that, you'd typically make a [POST](https://graphql.org/learn/serving-over-http/#post-request) to the GraphQL endpoint.  In a deployment pipeline, that might be from a script or in-code, but you can also use a GraphQL client like [insomnia](https://insomnia.rest).  In the post request, you'll need to set the authorization header with `X-GraphSchemaIO-ApiKey key-id:key-secret`, replacing `key-id` and `key-secret` with the authentication credentials you were supplied with.

That environments query will return a typical GraphQL response like

```
{
  "data": {
    "queryEnvironment": [
      {
        "id": "0x7",
        "createdAt": "2019-04-10T22:26:40.6818937Z",
        "name": "Test"
      }
    ]
  },
  "errors": []
}
```

Adding a Dgraph instance is just a matter of running the `addDgraphInstance` mutation.  For example:

```
mutation addDgraphInstance($dgInput: DgraphInstanceInput!) {
  addDgraphInstance(inputData: $dgInput) {
    id
  }
}
```

You'll need to also supply input variables linking to the environment where you want to create the instance and giving the specifications of the Dgraph.

```
{
	"dgInput": {
		"replicas": 1,
		"shards": 1,
		"storageGB": 3,
		"env": {
			"id": "0x7"
		}
	}
}
```

Because this is an alpha, and your playing the role of a customer who bought an environment in which you can only provision basic instances, you can't replicate or shard your data or request machine specs.  In the full version, you can spin up Dgraph instances with higher spec machines, shard your database and replicate those shards across multiple machines.

(Note that the operations currently present an `Id` that maps directly to a Dgraph UID in the backend database.  That's just for my testing and tracking, and will disapear soon.  After that, you'll only see an id I mint for you.  That'll be something like the `dgraphId` currently presented, e.g: `"dgraphId": "ab075ee5"`.

It takes a maximum of about 2 minutes for the instance to spin up.  Once the instance has been deployed, you can grab out all it's connection details by supplying the id you got from the mutation into the GraphQL query:

```
query getDgraphInstance($dgInput: ID!) {
  getDgraphInstance(id: $dgInput) {
    dgraphId
    address
    certificates {
      caCert
      clientCert
      clientKey
    }
  }
}
```

Currently, while the instance is spinning up you won't get a response.  You know it's up when `getDgraphInstance` returns all the details.  Soon you'll get a response indicating "pending" or "deploying" while the instance being created.  After it's up for a second or two, you can still get a response of `"Status(StatusCode=Unknown, Detail=\"Please retry again, server is not ready to accept requests\")"` from Dgraph.  That just means all the infrastructure is deployed, but Dgraph alpha and zero haven't completely sorted out themselves out, which only takes a few seconds.

Once you've got an instance deployed, you can contact it over secured grpc in the usual ways.  For example, with the [Dgraph go client](https://github.com/dgraph-io/dgo), that would be something like:

```
peerCert, err := tls.LoadX509KeyPair(clientCert, clientKey)
if err != nil { ... }

caCertPool := x509.NewCertPool()
caCertPool.AppendCertsFromPEM(caCert)

tls := credentials.NewTLS(&tls.Config{
	Certificates: []tls.Certificate{peerCert},
	RootCAs:      caCertPool,
})

conn, err := grpc.Dial(address, grpc.WithTransportCredentials(tls))
if err != nil { ... }
defer conn.Close()

dc := api.NewDgraphClient(conn)
dg := dgo.NewDgraphClient(dc)
```

In the [C# client](https://github.com/MichaelJCompton/Dgraph-dotnet), it would be:

```
var client = DgraphDotNet.Clients.NewDgraphClient();

var tls = new SslCredentials(caCert, new KeyCertificatePair(clientCert, clientKey));

client.Connect(address, tls);
```

### How to Destroy a Dgraph Instance

Run the `deleteDgraphInstance` mutation with the id of the instance you want to destroy.

```
mutation deleteDgraphInstance($instance: ID!) {
  deleteDgraphInstance(inputData: $instance)
}
```

That's it, after that, it's gone.

## What's the Underlying Technology

GraphSchema.io is a GraphQL API built using [GraphSchema](https://github.com/MichaelJCompton/GraphSchemaTools).  That means GraphSchema.io is a really thin GraphQL layer backed by a GraphSchema store (which is in turn backed by Dgraph).  Because GraphSchema can do so much of the work of building a GraphQL API, GraphSchema.io turns out to be a GraphQL schema file defining the backing store and a really thin authentication and business logic layer.  GraphSchema gives you loads of power for little work!

Watch out for rolling updates of GraphSchema with all the features that make this possible.

The Dgraph/GraphSchema instances themselves are hosted in a GCP kubernetes cluster

## Where's this Going?

I'm using GraphSchema.io constantly.  I use it for development and testing of GraphSchema and the Dgraph C# client library.  As I need features to help me do that, I'm adding them to GraphSchema.io.  I rely on it because I need it to run smoothly and work well with my deployment and testing pipelines.  So I'm willing to support it and make GraphSchema.io and GraphSchema awesome!

I'd love other people to use it to!

I'm intending to run the free alpha with limited users for a month or so (with Dgraph instances starting now, and GraphSchema instances starting mid-late April).  After that, if all looks good, I'll open up a beta phase to more users, but I'd have to charge a cost to cover the hosting costs.  Beyond that, if enough people love it a much as I do, I'd be happy to open up more features, machine options, etc., as required by those using it.

### What's happening now...

There's other bit's not opened up in the alpha.  For example:

- taking backups
- restoring from backups
- starting from uploaded data

I'll be working on any issues from the alpha and opening those features up to the alpha when they can be self-serviced easily.
