```
POST /save/bookmark

url=https%3A%2F%2Fdevtalk.nvidia.com%2Fdefault%2Ftopic%2F957814%2Flinux%2Fprime-and-prime-synchronization%2F&replace=&description=PRIME+and+PRIME+Synchronization+-+NVIDIA+Developer+Forums&tags=nvidia%2Clinux%2Cgpu&note=The+good+stuff%3B+multiple+GPUs+hooked+up+to+a+single+display+server.+Should+make+SLI+possible+and+laptop+power+management+with+a+discrete+GPU+work.&private=true
```

Namely, send everything, all bookmark metadata, and it will be updated:

 - url=$url
 - replace=(null)
 - description=$description
 - tags=$tags
 - note=$note
 - private=$private