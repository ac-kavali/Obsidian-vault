
To copy the ios from tftp server to your cisco device : 
the difference between the ftp and tftp is you should configure user and pass if you use ftp using the comond : 
`ip ftp username xxxxx then ip ftp password xxxxxx`
1. Get the version of the ios : using `show verion` or using `show flash`
2. Run : `copy tftp: flash:`
3. boot the os: `boot system flash:<image-name>`
4. use `reload` to reboot the device 
5. you can delete the old image using `delete flash:<old-image>`
![[tftp_and_ftp_commands.png]]

![[copynewiosimage.jpeg|755]]