Welcome to the nifi-docs wiki!

# # nifi的三个显著特点

### ### 1) Support for high/extreme volumes is core to the framework

In common with other frameworks, channels (called Connections in NiFi) are used to connect components together. Connections have relationships to Processors which define under which conditions messages should flow through a connection (for example, many processors will have Success & Failure relationships to determine the onward processing of their inputs depending on outcome).

NiFi however makes it very easy to define behaviour when data starts to back up on any of these connections, including when back-pressure should start to be applied to upstream components and how to prioritise and expire queued data without requiring the user to plug-in additional technologies (such as queueing services).

Discarding of data can be useful where we're processing purely informational data however is unlikely to be applicable to financial message processing systems where typically every message must be handled. Prioritisation however (coupled with NiFi's flexible resource management) is extremely valuable for ensuring that urgent messages get processed first, even under heavy load.

### ### 2) Recorded lineage for each message as it flows through the system

While other integration frameworks can track messages as they are routed around flows, NiFi goes further, recording each step a message takes in the flow and storing its state (content & attributes) before and after each stage. That information can be securely browsed after the fact to see how the message evolved. This provides a basic lineage story describing which processors affected the message and, where routing was involved, which paths a message took.

There are some limitations with the existing UI (the flow of a message appears linear, even if it was split during processing, and from a given lineage you can't drill down into the detail), however all of the information is available from the main data provenance display.

More significant however is the increased latency this causes. Between each processor the message must be serialised and persisted to the content store (disk), then the next processor in the chain must deserialise the message in order to work with it. This is consistent with most of the supplied NiFi processors working with XML & JSON - by keeping data in its textual format it is trivial to serialise and deserialise it.

Financial service institutions are required to work with a large range of message formats some of which use common syntaxes (such as as JSON or XML, hopefully schema-governed) and also some less prevalent (such as SWIFT MT or bespoke CSV/fixed width formats). Determining where data is in a message (and even how to read the textual data) is complex and not knowledge we look to spread across multiple processors in our system, thus it is common to parse these messages into Java objects and then use abstractions to hide the specifics of each message. Parsing can be comparatively expensive however which is where the next problem comes in - because everything is serialised between processors, our format-savvy parsing Processor cannot simply hand off its parsed object tree to the next step in the flow - it needs to be converted to a serialisable format which means either handing on a textual format (iO can represent any message as XML or JSON, with the performance issues and knowledge-leak that this creates for downstream processors) or serialising the Java object tree which itself is expensive. C24's Preons actually solve this latter problem nicely as they store the entire object tree in a single byte array which has a virtually zero (de)serialisation time. This however leads to the next problem....

### ### 3) Isolation of Processors to avoid conflicts

One of the big headaches of building a large system is managing clashes between dependencies. Rather than adopt OSGi (which would require compatible jars), NiFi introduces a custom packaging format (NAR) for Processors which bundles all of a Processor's dependencies. Each Processor has a dedicated ClassLoader which restricts its visible classes to those in the NAR. This makes it extremely easy to take an existing Processor and to use it in your NiFi flow without fear of conflict with other Processors.

The upshot of this is that the bundling for a Processor needs to contain all the classes on which it will operate - if you wish to use message-specific classes then every Processor which operates on those classes (even if via reflection or base types/interfaces) will need to bundle those classes in its NAR prior to deployment. If one of your upstream systems changes the types of the messages it sends you, you will need to rebuild & redeploy your NAR and restart your NiFi processes *before* you receive messages. This can create some serious coordination issues in large production systems.

NiFI's solution to this requires you to adopt Avro as your serialisation mechanism. Avro can deserialise in the absence of dedicated classes, however the resulting data structure is generic (hence not type-safe) and needs to be fully deserialised before any part of it can be queried (which is comparatively slow). It also requires to you create Avro schemas for your data structures in advance (although these can be generated by reflection to some degree).

Update: Thanks to @joewitt26 who pointed out that NARs can contain multiple Processors and share a parent ClassLoader - this can help simplify the deployment challenges discussed in the above.

Conclusion

NiFi offers a compelling option for users looking for secure integration between multiple actors in an enterprise architecture. Its (albeit basic and coarse-grained) data lineage support outstrips any similar support from its nearest rivals, as does its web-based design and monitoring UI. However it seems unlikely to replace the lighter-weight frameworks at a lower level, where dependency management is simpler and latency is key. Financial Institutions concerned about regulatory compliance and reporting are also likely to need far more detail on message lineage than simply tracking the inputs and outputs from a Processor. As such while it will form a valuable part of an ecosystem, in its current form it is unlikely to be integral to an FS organisation's low-latency processing and lineage requirements - such concerns being implemented elsewhere and potentially exposed to NiFi as a coarse-grained Processor. Now that Onyara (the company behind NiFi) has been acquired by Hortonworks, it will be very interesting to see how NiFi develops.