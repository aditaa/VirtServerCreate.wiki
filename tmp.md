<?php
// set vars

$host="https://host.geek:10000";
$username="root";
$password="chaDap3a";

// create a new cURL resource
if(function_exists('curl_init')){
$ch = curl_init();

// set URL and other appropriate options
curl_setopt($ch, CURLOPT_VERBOSE, true);
curl_setopt($ch, CURLOPT_URL, "$host/virtual-server/remote.cgi?program=list-domains");
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
curl_setopt($ch, CURLOPT_USERPWD, "$username:$password");
curl_setopt($ch, CURLOPT_HTTPAUTH, CURLAUTH_BASIC);

//disable ssl checking
curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, false);
curl_setopt($ch, CURLOPT_SSL_VERIFYHOST, false);
// grab URL and pass it to the browser
$data = curl_exec($ch);
$info = curl_getinfo($ch);
// close cURL resource, and free up system resources
curl_close($ch);

foreach ($info as $value) {
    echo "$value <br>";
}

echo $data;


}else 'curl is not available, please install';

?>
