### Docker

__Stop all docker containers__

<code>
docker stop $(docker ps -aq)
</code>

### cURL
__List all zones__
curl http://localhost:8080/listZones -i

### Maven
__ Increase version number in bundle __
<code>
mvn versions:set -DnewVersion=<major>.<minor>.<build_or_issueId>-SNAPSHOT
</code>
### Git

__Reset to last commit__
<code>
git reset HEAD
</code>

__ Delete untracked files and directories __
<code>
git clean -fd
</code>

