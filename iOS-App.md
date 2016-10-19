[https://developer.apple.com/library/content/documentation/IDEs/Conceptual/AppDistributionGuide/UploadingYourApptoiTunesConnect/UploadingYourApptoiTunesConnect.html]

아이콘 밑에 보이는 어플이름을 좀 바꾸고 싶다면...?? [http://blog.yagom.net/m/38]


1. Django createsuperuser 
> vagrant@precise64:~$ sudo -u edxapp /edx/bin/python.edxapp /edx/app/edxapp/edx-platform/manage.py lms --settings=aws createsuperuser --username olabi
> 2016-04-20 16:34:39,949 INFO 5376 [dd.dogapi] dog_stats_api.py:66 - Initializing dog api to use statsd: localhost, 8125
> System check identified some issues:
> WARNINGS:
> wiki.ArticleRevision.ip_address: (fields.W900) IPAddressField has been deprecated. Support for it (except in historical migrations) will be removed in Django 1.9.
> HINT: Use GenericIPAddressField instead.
> Email address: heosung@gmail.com
> Password: 
> Password (again): 
> Superuser created successfully.
> vagrant@precise64:~$ 

2.http://0.0.0.0/admin 로그인 후 Oauth2 Client 추가 

3. default_config/local.yaml 에 OAUTH_CLIENT_ID 추가하면 앱에서 로그인 됩니다.

![screenshot](http://cafeptthumb2.phinf.naver.net/20160421_264/olabi_1461222881754zrWUr_PNG/Screen_Shot_2016-04-21_at_4.03.31_PM.png?type=w740)