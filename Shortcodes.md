
|Nom         |Description                               | Exemple                                       |
|------------|------------------------------------------|-----------------------------------------------|
|FM_photo_url|Return vehicle pic URL                    |[FM_photo_url photo_id='1' post_id='1']        |
|FM_info     |Return a vehicle information              |[FM_info info_name='year' post_id='1']         |

__FM_info *info_name* parameters list__

* `type` : Return vehicle type
* `brand` : Return vehicle brand
* `model` : Return vehicle model
* `year` : Return vehicle year
* `price` : Return price
* `km` : Return vehicle mileage
* `doorNbr` : Return vehicle doors number
* `chf` : Return vehicle fiscal power
* `ch` : Return vehicle power
* `gearbox` : Return vehicle gearbox type
* `fuel` : Return fuel
* `circulation` : Return the first circulation date 
* `color` : Return vehicle color
* `warranty` : Return vehicle warranty
* `width` : Return vehicle width
* `conso` : Return vehicle fuel consommation
* `trunk` : Return volume of the luggage

*__Note:__ To get the vehicle content, you can use the `the_content()` WordPress function in a Loop.*