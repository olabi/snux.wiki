[https://openedx.atlassian.net/wiki/display/OpenOPS/Native+Open+edX+Ubuntu+12.04+64+bit+Installation]

Automated installation
You will run two scripts to accomplish the installation. Please read the contents of the scripts before running this to ensure you are aware of everything they will do: they are quite extensive. The scripts require that the running user can run commands as '''root''' via sudo.
 wget https://raw.githubusercontent.com/edx/configuration/master/util/install/ansible-bootstrap.sh -O - | sudo bash
 wget https://raw.githubusercontent.com/edx/configuration/master/util/install/sandbox.sh -O - | bash
If you want to install an [https://openedx.atlassian.net/wiki/display/DOC/Open+edX+Releases Open edX release], such as Dogwood, just set the OPENEDX_RELEASE variable before running the scripts. For example: 
 $ export OPENEDX_RELEASE=the-tag/you-want-to-install
 $ wget https://raw.githubusercontent.com/edx/configuration/$OPENEDX_RELEASE/util/install/ansible-bootstrap.sh -O - | sudo bash
 $ wget https://raw.githubusercontent.com/edx/configuration/$OPENEDX_RELEASE/util/install/sandbox.sh -O - | bash
<pre style="color: red;">
TASK: [mysql | Look for mysql 5.6] ******************************************** 
failed: [localhost] => {"changed": false, "cmd": "dpkg -s mysql-server", "delta": "0:00:00.020949", "end": "2016-10-05 13:13:07.972576", "rc": 1, "start": "2016-10-05 13:13:07.951627", "stdout_lines": [], "warnings": []}
stderr: Package `mysql-server' is not installed and no info is available.
Use dpkg --info (= dpkg-deb --info) to examine archive files,
and dpkg --contents (= dpkg-deb --contents) to list their contents.
...ignoring
TASK: [rbenv | check ruby-build installed] ************************************ 
failed: [localhost] => {"changed": true, "cmd": ["test", "-x", "/usr/local/bin/ruby-build"], "delta": "0:00:00.004055", "end": "2016-10-05 14:41:38.540405", "rc": 1, "start": "2016-10-05 14:41:38.536350", "warnings": []}
...ignoring
TASK: [rbenv | check ruby {{ forum_ruby_version }} installed] ***************** 
failed: [localhost] => {"changed": true, "cmd": "rbenv versions | grep 1.9.3-p551", "delta": "0:00:00.086749", "end": "2016-10-05 14:41:45.447651", "rc": 1, "start": "2016-10-05 14:41:45.360902", "warnings": []}
stderr: Warning: no Ruby detected on the system
...ignoring
</pre>