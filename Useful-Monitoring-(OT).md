## Preamble & Useful Links
1. Content below in Kibana Query Language, unless otherwise specified.
2. Sample Kibana Query Language examples can be found [here](https://docs.publishing.service.gov.uk/manual/kibana.html) as well as [here](https://www.elastic.co/docs/explore-analyze/query-filter/languages/kql#_combining_multiple_queries)
3. SANS [Network Forensics Poster](https://github.com/deepanshusood/SANS-Posters/blob/main/36.%20Network%20Forensics%20Poster.pdf) for tips on ELK, Arkime & suspicious behaviour in network traffic

## Sample Incident Tracker
| Activity ID | Activity Date | Activity Time | Query Used | Log Source | IT or OT | Observations |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | YYYY-MM-DD | HH:MM:SS | Link to Query | OpenEMR Web Logs | IT | Observed potential PHP webshell activity in web logs |

## Persistence - OpenEMR Audit Logs 
- Monitor creation of user in OpenEMR
```
category : "security-administration" and event : "insert" and comments : ("INSERT INTO users" or "INSERT INTO users_secure")
```

## Persistence - OpenEMR Web Server Access Log
```
http.request.method : "POST" and url.path : "/interface/usergroup/usergroup_admin.php" and not url.query : \*id=*
```

## Persistence & Privilege Escalation - OpenEMR Audit Log
```
category : "security-administration" and comments : ("gacl_groups_aro_map" or "gacl_acl" or "gacl_aco_map" or "gacl_aro_groups")
```

## Persistence & Privilege Escalation - Web Server Access Log
```
http.request.method : "POST" and url.path : ("/interface/usergroup/adminacl.php" or /gacl/admin/*)
```

## Persistence & Defense Evasion - OpenEMR Audit Log 
- Monitoring Account Reactivation or Password Reset
```
category : "security-administration" and event : "update" and comments : ("UPDATE users" or "UPDATE users_secure") and comments : ("active" or "password" or "pwd")
```

## Initial Access & Privilege Escalation - Web Server Access Log
- Monitor for anomalous default admin Login
```
http.request.method : "POST" and url.path : "/interface/main/main_screen.php" and user.name : "admin"
```

## Persistence - Non-Admin User Executing Security Changes
- Monitor non-Admin User Executing Security Changes
```
category : "security-administration" and not user : ("admin" or "administrator") and comments : ("users_secure" or "gacl_groups_aro_map" or "gacl_acl")
```

## Persistence - Unexpected PHP Execution in Upload/Public Folders
- Inspect web server logs for unexpected PHP execution
```
http.request.method : ("POST" or "GET") and url.path : (/sites/default/documents/* or /public/* or /custom/*) and url.extension : "php"
```

## Collection - Bulk Patient Reports or CCDA/CCR Exports
- Inspect OpenEMR Audit Log for bulk reports / exports
```
event : ("export" or "view") and category : ("patient-record" or "report") and comments : ("ccr" or "ccd" or "qrda" or "patient_data")
```

## Collection - Bulk Report or FHIR $export Calls
- Inspect Web Server Access Log for bulk reports or exports
```
url.path : (/interface/reports/* or /ccr/* or /apis/*/Patient/$export) and http.response.status_code : 200
```