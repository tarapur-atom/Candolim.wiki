## Notes
* **SRE is an engineering discipline devoted to helping an organization sustainably achieve the appropriate level of reliability in their systems, services, and products**
* Consider SRE as a class that implements DevOps 
* **Systems administrator, or sysadmin, approach to service management** involves assembling existing software components and deploying them to work together to produce a service. Sysadmins are then tasked with running the service and responding to events and updates as they occur. As the system grows in complexity and traffic volume, generating a corresponding increase in events and updates, the sysadmin team grows to absorb the additional work. Because the sysadmin role requires a markedly different skill set than that required of a product’s developers, developers and sysadmins are divided into discrete teams: "development" and "operations" or "ops."
* SRE process: 
  * Define availability 
  * Level of availability 
  * Plan in case of failure
  * Communicate Service level objectives (SLOs) across organisation 
* Measuring availability - Service level indicators (SLIs) 
  * Request latency
  * Batch throughput
  * Failure per request
  * SLIs are used by SRE and product teams 
These indicators are aggregated over time and viewed as a percentile over median or ratios. 
* SLOs
  * Building target for a collection of SLIs
  * Upper and lower bounds  
  * SLOs are used by SRE and product teams 
* SLA 
  * A commercial agreement between customer and service provider about what service levels are acceptable and what happens if they are not met. 
* SLAs are used by sales and customer teams 
* SLIs drive SLO which inform SLAs

## References 
* https://sre.google/sre-book/table-of-contents/