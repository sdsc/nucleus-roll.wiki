## Attendees ##
 
 * Rick
 * Mahidhar
 * Trevor
 * Phil
 * Gregor
 * Fugang
 * Dima

## Agenda ##

 * Hardware status
    - Front end up
    - Dima working to stand up basic cluster
    - Issues for discussion with Phil (KVM roll needs updating to latest CentOS)
 * IU travel plans
    - All set
    - Flights booked, hotel reserved
 * API design
    - Design command line interface first
    - Then step down to command line interface
    - Swagger (YAML specification for REST API)
    - Need to maintain semantics of cluster
    - First API milestone: boot cluster without scheduler
    - All API calls should asynchronous: make call, then get status
    - Cluster status: front end and all associated compute nodes
    - Front end is distinct subresource, has it's own status
    - Primary notification is via user polling (limit requests if needed); maybe an email notification later
    - API documentation needs be broken up into user facing (/api) and adminstrative (/admin) (storage, VLANs,etc.)
 * Storage Roll
    - Issues with database access (too many database connections?)

## Action Items ##

 * Send IU team parking info (Rick)
 * Agenda for sprint next week (Rick, Phil)
 * Dima and Gregor to take second pass at API tomorrow 9/16
 * Dima to troubleshoot storage roll database issues
 * Need development cluster up for next week (Christopher, Dima, Trevor)
 