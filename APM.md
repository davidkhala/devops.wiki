# Application Performance Monitoring
[AWS definition](https://aws.amazon.com/cn/what-is/application-performance-monitoring/)




## Real user monitoring (RUM)
part of APM 
- helps capture and analyze every event that your users make within your application or website.

Business value: the user experience could be impacted by various external factors, RUM identity them

A small JavaScript code is injected into the website's header or footer. It captures metrics
- redirection time, DNS lookup time, connection time; network time; backend time; and frontend time
- the number of JavaScript errors, AJAX calls, and user sessions; 

Compared to Google Analytics focusing on user behavior, RUM is for app performance and UX

Vendors: Datadog, Akamai mPulse, New Relic Browser, AppDynamics Browser, Dynatrace

## Synthetic monitoring (aka. real browser monitoring, RBM)
assessing your website performance
- By test your webpage workflows by simulating the page in various browsers from different locations
- Have no metrics from network latency or a slow ISP connection

# vendors

## Apache SkyWalking
