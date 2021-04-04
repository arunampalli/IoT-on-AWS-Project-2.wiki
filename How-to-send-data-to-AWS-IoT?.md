<!DOCTYPE html>
<html>
<head>
<title>How to send data to AWS IoT?</title>
</head>
<body bgcolor="#E9967A">
<center><h1>How to send data to AWS IoT?</h1>
<p>  Firstly, we start off by logging into the AWS account with the appropriate credentials. Under services in the AWS console we have to click “IoT Core” service.</p>
<p>  After which we click on Manage in the side navigation bar, under which we will find the Things option.</p>
<img src="http://csweb01.csueastbay.edu/~zj2972/Pictures/sc2.png" width="1000" height="500">
<p>  We then click on the "Create" button and then we’ll click on “Create a single thing” option.</p>
<img src="http://csweb01.csueastbay.edu/~zj2972/Pictures/sc4.png" width="1000" height="500">
<p>  After that we will be creating a “thing” by giving a unique name like “IoT_AWS”. Then by clicking next we navigate to next page where we’ll download certificates. In order to connect a device to AWS, we need the certificates. We should download them while creating the thing because we can’t download them later. Keep the public key and private key safely on the computer since we’ll need them later</p>
<img src="http://csweb01.csueastbay.edu/~zj2972/Pictures/sc5.png" width="1000" height="500">
<img src="http://csweb01.csueastbay.edu/~zj2972/Pictures/sc7.png" width="1000" height="500">
<p>  And also a root CA for AWS IoT content has to be copied by clicking on the download button which will bring up a page called CA certificates for server authentication. Under which we have to click on the Amazon Root CA 1. We then copy the certificate and store it on the local machine’s word document. And then, finally coming back to the page, we click on the Activate button.</p>
<img src="http://csweb01.csueastbay.edu/~zj2972/Pictures/sc9.png" width="1000" height="500">
<p>  Now, in the side navigation bar we go to Secure under which we click on Policies and click on Create and give a unique name like IoT_ESP32_policy. Under the add statement, * has to be given for Action section and Resource ARN section which means we can perform all action by all roles. Then Create.</p>
<img src="http://csweb01.csueastbay.edu/~zj2972/Pictures/sc10.png" width="1000" height="500">
<img src="http://csweb01.csueastbay.edu/~zj2972/Pictures/sc11.png" width="1000" height="500">
<p>  Then going to the Certificates tab under Secure. Where we will see the certificate and click on attach policy. Then we select the IoT_ESP32_policy that we created earlier. And activate it.</p>
<img src="http://csweb01.csueastbay.edu/~zj2972/Pictures/sc12.png" width="1000" height="500">
<img src="http://csweb01.csueastbay.edu/~zj2972/Pictures/sc13.png" width="1000" height="500">
<p>  Navigating back to the Things tab we click on the interact tab in it. Where you’ll see the the Rest API Endpoint under HTTPS which you copy it to the #define AWS_HOST in the Arduino IDE. Right under the HTTP you can find MQTT which uses topics to enable the applications and things to get, update or delete the state information for a Thing. The name of these topics start with $aws/things.thingName/shadow/update which we copy to the #define MQTT_TOPIC in the Arduino IDE.</p>
<img src="http://csweb01.csueastbay.edu/~zj2972/Pictures/sc14.png" width="1000" height="500">
<p>  We then bring up the certificate that we copied and saved. As well as the RSA private and the public key.</p>
<p>  We go to the Arduino IDE and then compile and upload it. Which will publish the Temperature and humidity data locally.</p>
<img src="http://csweb01.csueastbay.edu/~zj2972/Pictures/sc15.png" width="1000" height="500">
<p>  Then we go back to the AWS Console, under Test we click on the MQTT test client and specify the topic that we have to subscribe to i.e, MQTT_TOPIC in arduino ide code. Then clicking on the subscribe to the topic will bring up the Temperature and humidity data here on AWS.</p>
<img src="http://csweb01.csueastbay.edu/~zj2972/Pictures/sc16.png" width="1000" height="500">
<img src="http://csweb01.csueastbay.edu/~zj2972/Pictures/sc17.png" width="1000" height="500">
<p>
      Next topic- <a href="http://csweb01.csueastbay.edu/~hm6898/Files/Project%20Implementation"> Project implementation</a>
</p>
</center>
</body>
</html>
