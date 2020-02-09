## Design

Below is just a quick sketch for the design of the data related to playing the game.

### Action Types
- Create Session
- Join Session
- Bid
- Play

### Database schema
``` js
{
	"gameId": "id", //pk
	"connectionIds": ["id1", "id2", "id3", "id4"],
	"expiration": 0, // expiration ttl in epoch seconds
	"bidType": "type",
	"scores": [40, -480]
}
```

## Infrastructure

![image](https://user-images.githubusercontent.com/13893942/74096192-3cf42c00-4ac1-11ea-8442-421275411d72.png)

