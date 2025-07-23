## Query Format
| Query Type | Explanation |
|--|--|
| "value" | Search value across all fields |
| field:* | Only show results where field has data |
| field: "value" | Search value only in the specific field |
| field: "value*" | Search for value with wildcard after that |
| field.keyword: "value.world.com" | .keyword fields are not "analyzed" or have had its strings broken up by Elastic. You search what, you get what. Useful for searching whole specific strings. |
| field:"value1" AND field:"value2"| Search value1 and value2 in the specific fields, return results only if both matches |
| field:"value1" OR field:"value2" | Return data if value1 or value2 matches. |
| NOT field:"value1" | Return data if value1 is not in the field |
| field1:("value1" OR "value2") AND NOT field2:(value3 OR value4 or value5) | Search value1 or value2 in all fields. Return results where value3 OR value4 is not in field2 |

## Unique Values in Fields
To look for unique values in fields
1. Perform your query
2. Then click Field statistics

<img width="212" height="67" alt="image" src="https://github.com/user-attachments/assets/73d8ee91-789e-4ce2-9fba-802f7b771597" />


## Difference in searching with " " and no " "
- You may face different number of hits when using " " and no " "
- This is because certain fields are text based. Logstash processes text fields and you may get behaviour differences.
- Don't use " " for less stringent searches
  
**Without " "**  
<img width="272" height="114" alt="image" src="https://github.com/user-attachments/assets/b78529e3-dd62-483a-a5ea-4a4f45feb298" />
  
**With " "**  
<img width="278" height="105" alt="image" src="https://github.com/user-attachments/assets/7024eca1-59bc-46f7-8ae3-77c75a7afe96" />
