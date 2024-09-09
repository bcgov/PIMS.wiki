# Monitoring Logs

To assist in monitorying logs for debugging issues and capturing relevant information Kibana and Elasticsearch have been setup and configured.

**Kibana** is a free and open user interface that lets you visualize your Elasticsearch data and navigate the Elastic Stack. Do anything from tracking query load to understanding the way requests flow through your apps.

**Elasticsearch** is a distributed, RESTful search and analytics engine capable of addressing a growing number of use cases. As the heart of the Elastic Stack, it centrally stores your data for lightning fast search, fine‑tuned relevancy, and powerful analytics that scale with ease.

## Login
Direct Access: https://kibana-openshift-logging.apps.silver.devops.gov.bc.ca/

Access is also available through OpenShift. When viewing the details of pod, view the `Logs` tab, then select `Show in Kibana`.

![image](https://github.com/user-attachments/assets/1d9e2cb9-2b3b-4b65-9be5-2227a5a1dffd)

## Dashboard

![image](https://github.com/user-attachments/assets/845de423-b05f-44b8-9e0f-434e026a86a9)
## More Information

- [Kibana Guide](https://www.elastic.co/guide/en/kibana/7.9/index.html)
- [DevOps](https://github.com/bcgov/PIMS/blob/master/openshift/3.11/templates/logging/README.md)
