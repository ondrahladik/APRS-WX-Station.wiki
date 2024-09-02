Welcome to the APRS-WX-Station wiki!

# Enter your GPS location here
### 1. Your latitude _(For example in this format 5006.05N)_
``` c++
const char* latitude = "YOUR_LATITUDE";
```
### 2. Your longitude _(For example in this format 01426.92E)_
``` c++
const char* longitude = "YOUR_LONGITUDE"; 
```
# Set the APRS server here
### 3. Callsign without SSID
``` c++
const char* call = "YOUR_CALL";
```
### 4. Callsign with SSID (recommend SSID -13)
``` c++
const char* APRScall = "YOUR_CALL-13";  
```
``` c++
const char* APRSpassword = "YOUR_PASSWORD";
const char* host = "euro.aprs2.net";    
```