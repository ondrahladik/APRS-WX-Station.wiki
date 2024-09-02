**Don't forget to change to your values ​​in the code**  

**Upload this code to your ESP8266**

# GPS location
### 1. Your latitude
_for example in this format 5006.05N_
``` c++
const char* latitude = "YOUR_LATITUDE";
```
### 2. Your longitude
_for example in this format 01426.92E_
``` c++
const char* longitude = "YOUR_LONGITUDE"; 
```
# APRS server
### 3. Callsign without SSID
``` c++
const char* call = "YOUR_CALL";
```
### 4. Callsign with SSID 
_recommend SSID -13_
``` c++
const char* APRScall = "YOUR_CALL-13";  
```
### 5. APRS password 
_you can generate a password [here](https://www.ok1kky.cz/aprs-generator/)_
``` c++   
const char* APRSpassword = "YOUR_PASSWORD";
```
### 6. APRS server
_the list of all servers is [here](https://www.aprs-is.net/aprsservers.aspx)_
``` c++
const char* host = "euro.aprs2.net";    
```
# DB server
### 7. DB server
``` c++
const char* dbServerIP = "YOUR_SERVER";
```
### 8. DB port
``` c++
const int dbServerPort = YOUR_PORT;
```
### 9. DB script path
``` c++
const char* dbScriptPath = "/wx_station.php";
```
# MQTT server
### 10. MQTT server
``` c++
const char* mqttServer = "YOUR_SERVER";
```
### 11. MQTT port
_recommended port 1883_
``` c++
const int mqttPort = YOUR_PORT; 
```
### 12. MQTT topic
``` c++
const char* mqttTopic = "YOU_TOPIC"; 
```
# Other
### 13. Your altitude
_used to convert pressure to sea level pressure_
``` c++
float altitude = 230; 
```