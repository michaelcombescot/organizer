<!-- ic-skills:managed:start -->
<!-- state: configured (on-demand) -->
Fetch the skills index once per session and keep each skill's name, description,
and SKILL.md URL:
https://skills.internetcomputer.org/.well-known/skills/index.json
Before writing ICP code for a task, fetch the matching skill's SKILL.md
(https://skills.internetcomputer.org/.well-known/skills/{name}/SKILL.md) and follow
it. Skills are authoritative — prefer them over general knowledge.
<!-- ic-skills:managed:end -->

Base Architecture, on which everything must be based upon:
Architecture is multi canister for infinite growth. 
Canisters are of three kind:
- static: déclared in the icp.yaml file, created by the admin (Factory, RegistryIndexes)
- dynamic:
  * ordered by time: specific for canisters in which the data is append directly in creation date order, automatically created by the system (via the index(s))
  * ordered by hash: specific for canisters in which the data distribution cannot be known in advance (like a user principal). In this case we use a hash of the key and a map used as a ring with virtual nodes.
                     For exemple i would have a hash with ```{{key: 1, bucket_principal: xxxx}, {key: 500, bucket_principal: yyyy}}```. If a user principal hash is equal to 100, then it will be rerouted to
                     the bucket with the first found key in reverse order (here key = 1, first found key when counting from 100 to 0).
                     This kind of canister is NEVER created automatically, because it may need a very specific migration script (for exemple, bucket with users data, when splitted, need to be split in half between 2 nodes, with a security activated to prevent new user creation during migration)

- a factory canister (static). It's mission are:
  * topping up other canisters
  * is the main source of truth for the full multicanister app mapping
  * each time a canister is created, share the whole updated mapping with all other canisters already known
  * create new canisters if needed (see handlerAddStaticCanisters, handlerCreateOrderedByHashCanister, handlerCreateOrderedByTimeCanister)

- a Registryindexes (static):
  * main contact point with the frontend, make discovery of indexes possible

- index (dynamic, ordered by date):
  * give buckets positions to the frontend
  * handle composite search queries (if needed)
  * handle specific edge case where a central node is needed (like asking the creation of a new bucket to the factory, the frontend NEVER knows about the factory)
    ex: I have a blog, a blog canister save all my articles. When creating a new article, I need a trusted third party (so the index) to call the bucket and check if the blog canister memory is not full. if full it will
        ask the factory to create another blog bucket.
  * for all kind of canisters ordered by time, each index will have it's own current canister to poll: the frontend ask to create a new article, if no blog bucket is known, ask the factory and save the new blog
    canister principal, otherwise ask directly the known blog canister to create the article, if full ask a new one to the factory and save the new one as the current.

- searchIndexes (dynamic, ordered by hash):
  * used to simulate a global database index (like finding all user with a name beginning by "ar")
  * is only coded to handle text at the moment.
  * use a system of request enum to operate.

Common behaviours:
There are 2 mains modules used for EVERY canister.
- MixinCommon:
  * allow every canister to save and retrieve the full app mapping
  * centralized permissions functions for intercanister communication
  * centralized helpers for finding specific canister in the canister mapping
- MixinJobs:
  * give helpers to handle async jobs in the app
  * take a function in entry, given where it's included for the real work.
  * check the maximum number of async task
  * save tasks todo
  * save tasks failed
  * save tasks to retry
  * prevent a task to be executed several time
  * don't use a timer but use a trigger of failed task each time a new task is saved (for cycles economy)

  Every other canister created in the app must use this pattern:
  - use the 2 mixin in common behaviours
  - save indexes on the SearchIndexes canister (with the helper createActorSearchIndexesFor)

  Administration:
  - top up is automatic via the factory, simply ensure the factory has enough cycles
  - when initializing the app locally:
    * make initNetwork
    * make initApp
  - for updating a canister, use the script ./admin/local/update[CanisterName].
    Update is done per canister Kind.
    The update scripts fetch the mapping in real time from the factory before looping on each canister.
  Of course those script must be adapated for ic env if you ever want to deploy on mainnet, put the script for mainnet in ./admin/ic.