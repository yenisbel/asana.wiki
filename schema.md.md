## Schema

- USERS

full_name		
email	
	

password_digest
session_token	


- TEAM

description	
responsible
name

- TEAM MEMBERS

user_id	
team_id	


- PROJECTS

title	
team_id	
owner_id	
description		

- TASKS

project_id	
assigned_id	
creator_id	

prev_id	
next_id	
title	
description	
due_date	
priority_level	
progress	

