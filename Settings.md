Settings are located in the database in `options` table with `FM_settings` key. There are in JSON format.
Some settings can be change in FleetManager settings page (Settings/Fleet Manager).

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