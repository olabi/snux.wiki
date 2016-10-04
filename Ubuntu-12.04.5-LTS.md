$ sudo vi /etc/network/interfaces
> iface eth0 inet static
> address 147.46.153.xxx
> netmask 255.255.255.0
> gateway 147.46.153.1
> dns-search snu.ac.kr
> dns-nameservers 147.46.80.1 147.46.37.10 
 
$ sudo /etc/init.d/networking restart 

$ sudo reboot

$ sudo sh -c "echo 'deb http://download.virtualbox.org/virtualbox/debian '$(lsb_release -cs)' contrib non-free' > /etc/apt/sources.list.d/virtualbox.list" && wget -q http://download.virtualbox.org/virtualbox/debian/oracle_vbox.asc -O- | sudo apt-key add - && sudo apt-get update && sudo apt-get install virtualbox-5.0

$ sudo rm -fr /var/lib/apt/lists

$ sudo apt-get update -y
> Get:1 http://kr.archive.ubuntu.com precise Release.gpg [198 B]
> Get:2 http://kr.archive.ubuntu.com precise-updates Release.gpg [198 B]                                        
> Get:3 http://kr.archive.ubuntu.com precise-backports Release.gpg [198 B]                                      
> Get:4 http://kr.archive.ubuntu.com precise Release [49.6 kB]                                                  
> Get:5 http://kr.archive.ubuntu.com precise-updates Release [55.4 kB]                                       
> Get:6 http://download.virtualbox.org precise Release.gpg [198 B]                                                                                  
> Get:7 http://kr.archive.ubuntu.com precise-backports Release [55.5 kB]                                                                  
> Get:8 http://kr.archive.ubuntu.com precise/main Sources [934 kB]                                                                     
> Get:9 http://download.virtualbox.org precise Release [6,914 B]                                             
> Get:10 http://download.virtualbox.org precise/contrib amd64 Packages [2,169 B]                                       
> Get:11 http://kr.archive.ubuntu.com precise/restricted Sources [5,470 B]                                                           
> Get:12 http://kr.archive.ubuntu.com precise/universe Sources [5,019 kB]                                                               
> Get:13 http://download.virtualbox.org precise/non-free amd64 Packages [14 B]                          
> Get:14 http://download.virtualbox.org precise/contrib i386 Packages [2,176 B]                                
> Get:15 http://download.virtualbox.org precise/non-free i386 Packages [14 B]                                        
> Ign http://download.virtualbox.org precise/contrib TranslationIndex                                            
> Ign http://download.virtualbox.org precise/non-free TranslationIndex                                    
> Ign http://download.virtualbox.org precise/contrib Translation-en_US                                     
> Ign http://download.virtualbox.org precise/contrib Translation-en                                         
> Ign http://download.virtualbox.org precise/non-free Translation-en_US             
> Ign http://download.virtualbox.org precise/non-free Translation-en                                        
> Get:16 http://security.ubuntu.com precise-security Release.gpg [198 B]            
> Get:17 http://security.ubuntu.com precise-security Release [55.5 kB]    
> Get:18 http://kr.archive.ubuntu.com precise/multiverse Sources [155 kB]
> Get:19 http://kr.archive.ubuntu.com precise/main amd64 Packages [1,273 kB]                
> Get:20 http://kr.archive.ubuntu.com precise/restricted amd64 Packages [8,452 B]              
> Get:21 http://kr.archive.ubuntu.com precise/universe amd64 Packages [4,786 kB]                
> Get:22 http://security.ubuntu.com precise-security/main Sources [143 kB]                     
> Get:23 http://kr.archive.ubuntu.com precise/multiverse amd64 Packages [119 kB]                 
> Get:24 http://kr.archive.ubuntu.com precise/main i386 Packages [1,274 kB]                  
> Get:25 http://kr.archive.ubuntu.com precise/restricted i386 Packages [8,431 B]               
> Get:26 http://kr.archive.ubuntu.com precise/universe i386 Packages [4,796 kB]       
> Get:27 http://security.ubuntu.com precise-security/restricted Sources [4,476 B]    
> Get:28 http://security.ubuntu.com precise-security/universe Sources [52.2 kB]                 
> Get:29 http://security.ubuntu.com precise-security/multiverse Sources [3,045 B]              
> Get:30 http://security.ubuntu.com precise-security/main amd64 Packages [635 kB]               
> Get:31 http://security.ubuntu.com precise-security/restricted amd64 Packages [11.6 kB]         
> Get:32 http://security.ubuntu.com precise-security/universe amd64 Packages [136 kB]               
> Get:33 http://security.ubuntu.com precise-security/multiverse amd64 Packages [3,365 B]         
> Get:34 http://security.ubuntu.com precise-security/main i386 Packages [702 kB]                    
> Get:35 http://kr.archive.ubuntu.com precise/multiverse i386 Packages [121 kB]                  
> Get:36 http://kr.archive.ubuntu.com precise/main TranslationIndex [3,706 B]                 
> Get:37 http://kr.archive.ubuntu.com precise/multiverse TranslationIndex [2,676 B]                     
> Get:38 http://kr.archive.ubuntu.com precise/restricted TranslationIndex [2,596 B]                                 
> Get:39 http://kr.archive.ubuntu.com precise/universe TranslationIndex [2,922 B]                                   
> Get:40 http://kr.archive.ubuntu.com precise-updates/main Sources [497 kB]                             
> Get:41 http://kr.archive.ubuntu.com precise-updates/restricted Sources [8,708 B]          
> Get:42 http://kr.archive.ubuntu.com precise-updates/universe Sources [131 kB]                
> Get:43 http://kr.archive.ubuntu.com precise-updates/multiverse Sources [10.5 kB]          
> Get:44 http://kr.archive.ubuntu.com precise-updates/main amd64 Packages [1,017 kB]          
> Get:45 http://security.ubuntu.com precise-security/restricted i386 Packages [11.6 kB]       
> Get:46 http://security.ubuntu.com precise-security/universe i386 Packages [144 kB]        
> Get:47 http://security.ubuntu.com precise-security/multiverse i386 Packages [3,535 B]    
> Get:48 http://security.ubuntu.com precise-security/main TranslationIndex [208 B]                
> Get:49 http://security.ubuntu.com precise-security/multiverse TranslationIndex [199 B]              
> Get:50 http://security.ubuntu.com precise-security/restricted TranslationIndex [202 B]              
> Get:51 http://kr.archive.ubuntu.com precise-updates/restricted amd64 Packages [16.2 kB]
> Get:52 http://kr.archive.ubuntu.com precise-updates/universe amd64 Packages [280 kB]
> Get:53 http://kr.archive.ubuntu.com precise-updates/multiverse amd64 Packages [17.1 kB]
> Get:54 http://kr.archive.ubuntu.com precise-updates/main i386 Packages [1,080 kB]   
> Get:55 http://security.ubuntu.com precise-security/universe TranslationIndex [205 B]
> Get:56 http://kr.archive.ubuntu.com precise-updates/restricted i386 Packages [16.1 kB]              
> Get:57 http://kr.archive.ubuntu.com precise-updates/universe i386 Packages [290 kB] 
> Get:58 http://kr.archive.ubuntu.com precise-updates/multiverse i386 Packages [17.3 kB]
> Get:59 http://kr.archive.ubuntu.com precise-updates/main TranslationIndex [208 B]   
> Get:60 http://kr.archive.ubuntu.com precise-updates/multiverse TranslationIndex [202 B]  
> Get:61 http://kr.archive.ubuntu.com precise-updates/restricted TranslationIndex [202 B]  
> Get:62 http://kr.archive.ubuntu.com precise-updates/universe TranslationIndex [205 B]    
> Get:63 http://kr.archive.ubuntu.com precise-backports/main Sources [5,922 B]
> Get:64 http://kr.archive.ubuntu.com precise-backports/restricted Sources [28 B]    
> Get:65 http://kr.archive.ubuntu.com precise-backports/universe Sources [44.2 kB]
> Get:66 http://kr.archive.ubuntu.com precise-backports/multiverse Sources [5,750 B]
> Get:67 http://kr.archive.ubuntu.com precise-backports/main amd64 Packages [6,477 B]
> Get:68 http://kr.archive.ubuntu.com precise-backports/restricted amd64 Packages [28 B]
> Get:69 http://kr.archive.ubuntu.com precise-backports/universe amd64 Packages [46.2 kB]
> Get:70 http://kr.archive.ubuntu.com precise-backports/multiverse amd64 Packages [5,419 B]
> Get:71 http://kr.archive.ubuntu.com precise-backports/main i386 Packages [6,478 B]  
> Get:72 http://kr.archive.ubuntu.com precise-backports/restricted i386 Packages [28 B]
> Get:73 http://kr.archive.ubuntu.com precise-backports/universe i386 Packages [46.1 kB]
> Get:74 http://kr.archive.ubuntu.com precise-backports/multiverse i386 Packages [5,413 B]
> Get:75 http://kr.archive.ubuntu.com precise-backports/main TranslationIndex [202 B] 
> Get:76 http://kr.archive.ubuntu.com precise-backports/multiverse TranslationIndex [202 B]
> Get:77 http://kr.archive.ubuntu.com precise-backports/restricted TranslationIndex [193 B]
> Get:78 http://kr.archive.ubuntu.com precise-backports/universe TranslationIndex [205 B]
> Get:79 http://kr.archive.ubuntu.com precise/main Translation-en [726 kB]
> Get:80 http://security.ubuntu.com precise-security/main Translation-en [262 kB]        
> Get:81 http://security.ubuntu.com precise-security/multiverse Translation-en [1,993 B]                 
> Get:82 http://kr.archive.ubuntu.com precise/multiverse Translation-en [93.4 kB]                            
> Get:83 http://kr.archive.ubuntu.com precise/restricted Translation-en [2,395 B]          
> Get:84 http://kr.archive.ubuntu.com precise/universe Translation-en [3,341 kB]          
> Get:85 http://security.ubuntu.com precise-security/restricted Translation-en [2,976 B]   
> Get:86 http://security.ubuntu.com precise-security/universe Translation-en [87.3 kB]                       
> Get:87 http://kr.archive.ubuntu.com precise-updates/main Translation-en [423 kB]                             
> Get:88 http://kr.archive.ubuntu.com precise-updates/multiverse Translation-en [10.1 kB]
> Get:89 http://kr.archive.ubuntu.com precise-updates/restricted Translation-en [3,869 B]
> Get:90 http://kr.archive.ubuntu.com precise-updates/universe Translation-en [168 kB]
> Get:91 http://kr.archive.ubuntu.com precise-backports/main Translation-en [5,737 B]
> Get:92 http://kr.archive.ubuntu.com precise-backports/multiverse Translation-en [4,852 B]
> Get:93 http://kr.archive.ubuntu.com precise-backports/restricted Translation-en [28 B]
> Get:94 http://kr.archive.ubuntu.com precise-backports/universe Translation-en [35.9 kB]
> Fetched 29.3 MB in 7s (3,798 kB/s)                                                                                                                
> Reading package lists... Done
$ sudo apt-get upgrade -y
> Reading package lists... Done
> Building dependency tree       
> Reading state information... Done
> The following packages have been kept back:
>   landscape-common linux-headers-generic-lts-trusty linux-image-generic-lts-trusty
> 0 upgraded, 0 newly installed, 0 to remove and 3 not upgraded.
