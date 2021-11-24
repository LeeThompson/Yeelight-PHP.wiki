> Usage examples, please note you will need to change the IP address to something valid for your environment.

# Example 1

<pre>
require "Yeelight.class.php";

$yee = new Yeelight("10.0.0.201", 55443);

$yee->set_power("on"); // power on
$yee->set_rgb(0xFF0000); // color to red
$yee->set_bright(50); // brightness to 50%

$yee->commit(); // changes are not sent to the bulb before commit() is called

sleep(10);
$yee->set_rgb(0x00FF00)->set_bright(100)->commit(); // calls return the object for fast chaining of commands

$status = $yee->get_prop("power")->commit(); // get current status
print_r($status);

$yee->disconnect();
</pre>


# Example 2

<pre>
require "Yeelight.class.php";

$yee = new Yeelight("10.0.0.201");
$yee->setDebug(true); // enable debug
$yee->setDelay(150); // slightly increase delay between commands
$yee->set_power("on"); // power on
$yee->set_rgb(0xFF0000); // color to red
$yee->set_bright(50); // brightness to 50%
$yee->commit(); // changes are not sent to the bulb before commit() is called

sleep(10);
$yee->set_rgb(0x00FF00)->set_bright(100)->commit(); // calls return the object for fast chaining of commands
$yee->setDelay(); // reset delay

$status = $yee->get_prop(["power", "bright", "rgb" ])->commit(); // get current status of power, brightness and color (rgb)
print_r($status);

$yee->disconnect();
</pre>