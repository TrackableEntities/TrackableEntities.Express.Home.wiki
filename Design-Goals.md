# Trackable Entities Express Design Goals

Here is a list of design goals for building **Trackable Entities Express**:

1. More focus on **libraries** than on **tools**

  - We should allow developers to use a set of libraries to quickly get up and running without relying as much on using special tools, such as T4 templates or Visual Studio extensions.
  - This will allow developers to use any kind of code editor or IDE on any platform, rather than requiring Visual Studio and Windows.
  - While the TE main tooling provided a great deal of productivity, it also resulted in less flexibility.

2. Better support for **plain old entities**

  - While server-side entities were pretty clean, only requiring an `ITrackable` interface, things were more complicated on the client, where collections needed to be of type `ChangeTrackingCollection<TEntity>` in order for graph change-tracking to take place correctly.
  - The easiest path for TE was to use EF with a *database-first* approach, reverse-engineering entities from an existing database schema using the EF design wizard or EF Power Tools, so that T4 templates could generate entities with embedded change trackers.
  - For TE Express, we should provide first-class support for a *code-first* approach with *plain old entities* that only need to implement `ITrackable`.  This will allow developers to write some entities from scratch and use EF Code First on the server-side with migrations.  Reverse engineering entities from an existing database would also be supported, but the entities would be simpler and much easier to share between client and server.

