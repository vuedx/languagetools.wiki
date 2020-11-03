### Does it work with Vetur?

Yes. Vetur and TS plugin are two approaches we've been trying to improve typescript support in IDEs. TS plugin has an option to disable certain features (already present in VTI) so that it can be used in vetur.

The primary focus of this project would be enabling TS server features for Vue, adding to vetur is secondary and optional. Watch [#2145](https://github.com/vuejs/vetur/pull/2145) if you're interested in vetur integration.


### Should I disable vetur when using the **TS plugin** or **Vue Language Features**?

No. You don't need to disable vetur but if you are reporting an issue it's better to disable and see how it behaves without vetur.


### Does this support Vue 2 projects?

No. But, it will support Vue 2 in the future.