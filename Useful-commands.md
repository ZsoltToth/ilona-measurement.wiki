### Docker

__Stop all docker containers__

<code>
docker stop $(docker ps -aq)
</code>

### cURL
__List all zones__

<code>
curl http://localhost:8080/listZones -i
</code>

### Maven
__Increase version number in bundle__

<code>
mvn versions:set -DnewVersion=<major>.<minor>.<build_or_issueId>-SNAPSHOT
</code>

### Git

__Reset to last commit__

<code>
git reset HEAD
</code>

__Delete untracked files and directories__

<code>
git clean -fd
</code>

