# curl file upload for fwupdate.cgi
// 이것만 동작함...결정적인 option은 --http1.0 ( lighttpd v.1.14.36)

curl -v -u admin:1111 --http1.0 -F 'fw=@fitt_firmware_full_N.dat' http://192.168.40.129/cgi/upload.cgi 