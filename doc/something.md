# Objectives
In this Exercise you will learn how to:

* Do App Connect Installation
* Do App Connect Configuration

# App Connect Installation (If needed)

1.  Install IBM App Connect operator as part of OpenShift Platform.<br>

2.  Create the namespace / project in OpenShift platform. E.g. masapp-connect <br>

3.  App Connect Operator version has to be carefully choosen. E.g. App Connect operator 1.5.2 in OCP 4.6 and 3.0 in OCP 4.8<br>

![img](img/hpueu_8.7/App_Conn_Installer.png)

4.  Provide the name for app connect, choose the right version<br>

5.  Choose the License Li<br>
    Choosing the right license name in related to operator version is provided in below link
    [License-Details](https://www.ibm.com/docs/en/app-connect/containers_cd?topic=resources-licensing-reference-app-connect-operator)

6.  Choose the License use as "AppConnectEnterpriseProduction"<br>
![img](img/hpueu_8.7/App_Connect_License.png)

7.  Choose the right "Channel Version"<br>
It is important to choose the right "Channel Version". Relevant channel version is mentioned in link above as part of Step-5

8.  Choose the "Storage type" as "persistent-claim"<br>

9.  Choose "Common Services" as "False"<br>

10. Provide the name for app connect, choose the right version, chooes the right project name and "Click" on Install <br>
Wait for about 3-5 mts. Operator shall be installed. Installation can be verified by clicking "Worloads --> Pods --> {Project/Namespace}.
Pods should be in "Running" Status

Link for App Connect installation --> https://www.ibm.com/docs/en/app-connect/containers_cd?topic=operator-installing-red-hat-openshift

11.  Once the operator is installed successfully, there will Integration link created in "Networking --> Routes". There is a URL created. E.g. <appconnectName-ui><br>
![img](img/hpueu_8.7/App_Connect_Route_UI.png)

# App Connect Configuration (If needed)

1.  Open App Connect application by clicking the URL in above step-11<br>

2.  Upon click the URL App-Connect Integration server opens. We need to now create / configure new Integration server to load the data files. Integration servers are created using "BAR" files that are made available as part of App-Connect setup<br>