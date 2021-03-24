Defibrillator creates a cache of offline players so that you can reference them by username in commands. This file is `defib_cache` in the run directory, where each line is in the format of `<uuid>*<username>`

This file is updated every 3 minutes (configurable) with players who have logged in. if you want to get all offline players in the cache, run `/defib recache import`. This will, in order

1. Get every unknown UUID
2. Match the unknown UUIDs with `usercache.json`
3. If there are any still unknown IDs, try to get the username from the Mojang api
4. Save all new users to the cache

if you want to save the cache manually for whatever reason, run `/defib recache`