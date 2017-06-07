# Cloudera Manager 5.10.0在CentOS7離線部署
## 前言  
Cloudera有三種安裝方式  
1. Installation Path A - Automated Installation by Cloudera Manager (Non-Production Mode)  
1. Installation Path B - Installation Using Cloudera Manager Parcels or Packages  
1. Installation Path C - Manual Installation Using Cloudera Manager Tarballs  

我們使用Installation Path C來進行部署
## 零、Cloudera Manager與CDH下載
**檔案較大建議先下載再進行部屬**  
Cloudera Manager下載：  
CM版本：cloudera-manager-centos7-cm5.10.0_x86_64.tar.gz]  
[http://archive.cloudera.com/cm5/cm/5/cloudera-manager-centos7-cm5.10.0_x86_64.tar.gz](http://archive.cloudera.com/cm5/cm/5/cloudera-manager-centos7-cm5.10.0_x86_64.tar.gz)  

CDH下載：  
CDH版本：5.10.0  
[http://archive.cloudera.com/cdh5/parcels/5.10.0/CDH-5.10.0-1.cdh5.10.0.p0.41-el7.parcel](http://archive.cloudera.com/cdh5/parcels/5.10.0/CDH-5.10.0-1.cdh5.10.0.p0.41-el7.parcel)

[http://archive.cloudera.com/cdh5/parcels/5.10.0/CDH-5.10.0-1.cdh5.10.0.p0.41-el7.parcel.sha1](http://archive.cloudera.com/cdh5/parcels/5.10.0/CDH-5.10.0-1.cdh5.10.0.p0.41-el7.parcel.sha1)

[http://archive.cloudera.com/cdh5/parcels/5.10.0/manifest.json](http://archive.cloudera.com/cdh5/parcels/5.10.0/manifest.json)