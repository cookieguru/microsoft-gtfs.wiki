If you can't run [Composer](https://getcomposer.org/), you can still run this script but will need to execute a few more steps to load dependencies.

Grab a copy of [phpgtfs](https://github.com/cookieguru/phpgtfs) either by cloning the repo or downloading the zip.  Extract it to the same folder where you have `builder.php`
Replace the line
```php
include 'vendor/autoload.php';
```
with:
```php
include 'phpgtfs-master/src/Collection.php';
include 'phpgtfs-master/src/Writer.php';
include 'phpgtfs-master/src/gtfs/Agencies.php';
include 'phpgtfs-master/src/gtfs/Calendar.php';
include 'phpgtfs-master/src/gtfs/FeedInfo.php';
include 'phpgtfs-master/src/gtfs/Routes.php';
include 'phpgtfs-master/src/gtfs/Shapes.php';
include 'phpgtfs-master/src/gtfs/Stops.php';
include 'phpgtfs-master/src/gtfs/StopTimes.php';
include 'phpgtfs-master/src/gtfs/Trips.php';
include 'phpgtfs-master/src/model/Agency.php';
include 'phpgtfs-master/src/model/Calendar.php';
include 'phpgtfs-master/src/model/FeedInfo.php';
include 'phpgtfs-master/src/model/Route.php';
include 'phpgtfs-master/src/model/Shape.php';
include 'phpgtfs-master/src/model/Stop.php';
include 'phpgtfs-master/src/model/StopTime.php';
include 'phpgtfs-master/src/model/Trip.php';
````