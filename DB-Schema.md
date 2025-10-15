<html>
<body>
<!--StartFragment--><h2 data-start="4467" data-end="4513">Database Schema (ERD Overview)</h2>
<h3 data-start="4515" data-end="4530"><strong data-start="4519" data-end="4530">1. User</strong></h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Field | Type | Notes
-- | -- | --
user_id (PK) | INT | Auto-increment
name | VARCHAR |  
email | VARCHAR | Unique
password | VARCHAR | Hashed
role | ENUM(STUDENT, STAFF, ADMIN) | Access control

</div></div><!--EndFragment-->
</body>
</html>