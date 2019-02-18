This page describes how to operate / use dnsphpadmin after successful installation, assuming some DNS zones are configured.

Here is example login page you can see after login to the application:
![](http://petr.insw.cz/dns/dns1.png)

This main page contains overview of all configured zones, each zone contains its status as well as server which is used to read its content (`dig AXFR`), and server which is used to perform changes. These are typically same, in most cases both values are pointing to zone master server.

When you click on a zone, tool will perform `dig AXFR` (full zone transfer) and display contents like this:
![](http://petr.insw.cz/dns/dns2.png)

In this view, you can see all existing records and if you have write access, you can also modify or delete each of them, using respective symbols on side.

In case you want to add a new DNS record, you can click tab `New / edit record` which looks like this:
![](http://petr.insw.cz/dns/dns3.png)