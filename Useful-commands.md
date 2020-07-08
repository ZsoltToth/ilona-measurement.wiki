### Docker

__Stop all docker containers__

<code>
docker stop $(docker ps -aq)
</code>

### cURL
__List all zones__
curl http://localhost:8080/listZones -i