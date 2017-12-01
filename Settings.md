Settings are located in the database in `options` table. There are in JSON format.

__Example:__

```
{
    "VehiclePostType" : {
        "display" : {
            "photo" : true,
            "FM_year" : true,
            "FM_doorNbr" : true,
            "FM_color" : true,
            "FM_warranty" : true
        },
        "default" : {
            "photoNbr" : 4
        }
    },
    "SocialNetwork" : {
        "facebook" : {
        	"enabled" : false,
        	"appId" : "my_app_id",
        	"appSecret" : "my_app_secret"
        }
    }
}
```