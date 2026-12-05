# How to use Secured Dashboard App
**Source:** https://support.optisigns.com/hc/en-us/articles/19589190970771-How-to-use-Secured-Dashboard-App

Displaying KPIs and reports on the screen is a common use case for enterprise customers, however, companies are using different reporting systems, which makes this a difficult task to accomplish. OptiSigns has delivered a [Web Scripting App](https://support.optisigns.com/hc/en-us/articles/1500012522362) for customers to access their password-protected reporting systems without coding, it also supports Multi-Factor Authentication, for details please follow this [article](https://support.optisigns.com/hc/en-us/articles/1500012522362-How-to-Use-the-Web-Scripting-App).

 Web Scripting App executes the scripts locally on the device, it is the recommended solution for customers to access their reports. However, there are still cases in which customers need another way to execute and display the reports. Below are a few examples. A Secured Dashboard is recommended in these situations. 

  
- Customers use the same account with MFA to authenticate on multiple devices. Since MFA is using a one-time passcode, it will error if multiple device authentications are started at the same time. 
- Customers have a mixed device fleet, like Windows and Android are used together. Reports may render differently on Windows and Android, which may cause inconsistency in the report presentation. 
- Customers have reports that take a long time to execute/load, and looking for ways to avoid showing the loading status on the screen.  
 Secured Dashboard App will take the same scripts you recorded with the Web Scripting App, put it to execute on a dedicated instance, and return a screenshot of the reports. It can help address all the situations mentioned above and more.