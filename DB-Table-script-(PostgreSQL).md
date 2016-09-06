**table members**
~~~
-- is_active 
-- 		W: Waited
--		A: Actived
--		L: Locked

-- is_admin
--		D: Developer
--		A: Administrator
--		O: Operator

drop table members;

create table members
(
	id			serial 					not null
,	user_id		integer					not null
,	profile		character varying(1000)
,	is_active	character varying(1) 	not null	default 'W'
,	is_admin	character varying(1) 	not null	default 'D'
,	created_at	timestamp(0) without time zone
,	updated_at	timestamp(0) without time zone
,	constraint mempers_pkey 		primary key(id)
,	constraint memebrs_fkey_user	foreign key(user_id)
		references users (id)  match simple
		on update no action on delete no action
)
;

alter table members owner to developer;

create index members_ix_01 on members using btree (is_active, is_admin);
~~~

**table: access_logs**

~~~
drop table access_log;

create table access_logs
(
	id			serial				 not null
,	user_id		integer				 not null
,	type		character varying(1) not null 
,	access_time	timestamp(0) without time zone	default current_timestamp
,	constraint access_logs_pkey			primary key(id)
,	constraint access_logs_fkey_user	foreign key(user_id)
		references users (id) match simple
		on update no action no delete no action
)
;

alter table access_logs owner to developer;
~~~