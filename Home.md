```
irb(main):001:0> Member.create(name: "taro")
   (0.1ms)  begin transaction
  SQL (0.6ms)  INSERT INTO "members" ("created_at", "name", "updated_at") VALUES (?, ?, ?)  [["created_at", "2015-05-14 07:24:28.144987"], ["name", "taro"], ["updated_at", "2015-05-14 07:24:28.144987"]]
   (0.7ms)  commit transaction
=> #<Member id: 1, name: "taro", created_at: "2015-05-14 07:24:28", updated_at: "2015-05-14 07:24:28">
irb(main):002:0> Member.create(name: "jiro")
   (0.1ms)  begin transaction
  SQL (0.4ms)  INSERT INTO "members" ("created_at", "name", "updated_at") VALUES (?, ?, ?)  [["created_at", "2015-05-14 07:24:34.708091"], ["name", "jiro"], ["updated_at", "2015-05-14 07:24:34.708091"]]
   (2.6ms)  commit transaction
=> #<Member id: 2, name: "jiro", created_at: "2015-05-14 07:24:34", updated_at: "2015-05-14 07:24:34">
irb(main):003:0> Member.create(name: "saburo")
   (0.1ms)  begin transaction
  SQL (0.4ms)  INSERT INTO "members" ("created_at", "name", "updated_at") VALUES (?, ?, ?)  [["created_at", "2015-05-14 07:24:39.507951"], ["name", "saburo"], ["updated_at", "2015-05-14 07:24:39.507951"]]
   (2.1ms)  commit transaction
=> #<Member id: 3, name: "saburo", created_at: "2015-05-14 07:24:39", updated_at: "2015-05-14 07:24:39">
irb(main):004:0> 
irb(main):005:0* 
irb(main):006:0* Project.create(name: "anken")
   (0.1ms)  begin transaction
  SQL (0.4ms)  INSERT INTO "projects" ("created_at", "name", "updated_at") VALUES (?, ?, ?)  [["created_at", "2015-05-14 07:25:12.651413"], ["name", "anken"], ["updated_at", "2015-05-14 07:25:12.651413"]]
   (0.8ms)  commit transaction
=> #<Project id: 1, name: "anken", created_at: "2015-05-14 07:25:12", updated_at: "2015-05-14 07:25:12">
irb(main):007:0> 
irb(main):008:0* 
irb(main):009:0* p = Project.find(1)
  Project Load (0.3ms)  SELECT  "projects".* FROM "projects"  WHERE "projects"."id" = ? LIMIT 1  [["id", 1]]
=> #<Project id: 1, name: "anken", created_at: "2015-05-14 07:25:12", updated_at: "2015-05-14 07:25:12">
irb(main):010:0> p
=> #<Project id: 1, name: "anken", created_at: "2015-05-14 07:25:12", updated_at: "2015-05-14 07:25:12">
irb(main):011:0> p.members
  Member Load (0.2ms)  SELECT "members".* FROM "members" INNER JOIN "memberprojects" ON "members"."id" = "memberprojects"."member_id" WHERE "memberprojects"."project_id" = ?  [["project_id", 1]]
=> #<ActiveRecord::Associations::CollectionProxy []>
irb(main):012:0> p.members << Member.find(1)
  Member Load (0.3ms)  SELECT  "members".* FROM "members"  WHERE "members"."id" = ? LIMIT 1  [["id", 1]]
   (0.1ms)  begin transaction
  SQL (0.4ms)  INSERT INTO "memberprojects" ("created_at", "member_id", "project_id", "updated_at") VALUES (?, ?, ?, ?)  [["created_at", "2015-05-14 07:25:50.590708"], ["member_id", 1], ["project_id", 1], ["updated_at", "2015-05-14 07:25:50.590708"]]
   (0.7ms)  commit transaction
=> #<ActiveRecord::Associations::CollectionProxy [#<Member id: 1, name: "taro", created_at: "2015-05-14 07:24:28", updated_at: "2015-05-14 07:24:28">]>
irb(main):013:0> p.members << Member.find(2)
  Member Load (0.2ms)  SELECT  "members".* FROM "members"  WHERE "members"."id" = ? LIMIT 1  [["id", 2]]
   (0.1ms)  begin transaction
  SQL (0.4ms)  INSERT INTO "memberprojects" ("created_at", "member_id", "project_id", "updated_at") VALUES (?, ?, ?, ?)  [["created_at", "2015-05-14 07:25:53.028639"], ["member_id", 2], ["project_id", 1], ["updated_at", "2015-05-14 07:25:53.028639"]]
   (2.1ms)  commit transaction
=> #<ActiveRecord::Associations::CollectionProxy [#<Member id: 1, name: "taro", created_at: "2015-05-14 07:24:28", updated_at: "2015-05-14 07:24:28">, #<Member id: 2, name: "jiro", created_at: "2015-05-14 07:24:34", updated_at: "2015-05-14 07:24:34">]>
irb(main):014:0> 
irb(main):015:0* 
irb(main):016:0* p.members
=> #<ActiveRecord::Associations::CollectionProxy [#<Member id: 1, name: "taro", created_at: "2015-05-14 07:24:28", updated_at: "2015-05-14 07:24:28">, #<Member id: 2, name: "jiro", created_at: "2015-05-14 07:24:34", updated_at: "2015-05-14 07:24:34">]>
irb(main):017:0> p.memberprojects
  Memberproject Load (0.3ms)  SELECT "memberprojects".* FROM "memberprojects"  WHERE "memberprojects"."project_id" = ?  [["project_id", 1]]
=> #<ActiveRecord::Associations::CollectionProxy [#<Memberproject id: 1, member_id: 1, project_id: 1, priority: nil, flag: nil, created_at: "2015-05-14 07:25:50", updated_at: "2015-05-14 07:25:50">, #<Memberproject id: 2, member_id: 2, project_id: 1, priority: nil, flag: nil, created_at: "2015-05-14 07:25:53", updated_at: "2015-05-14 07:25:53">]>
irb(main):018:0> k = Member.find_by(name: "taro")
  Member Load (0.3ms)  SELECT  "members".* FROM "members"  WHERE "members"."name" = 'taro' LIMIT 1
=> #<Member id: 1, name: "taro", created_at: "2015-05-14 07:24:28", updated_at: "2015-05-14 07:24:28">
irb(main):019:0> k.id
=> 1
irb(main):020:0> p.memberprojects.find_by(member_id: k.id)
  Memberproject Load (0.3ms)  SELECT  "memberprojects".* FROM "memberprojects"  WHERE "memberprojects"."project_id" = ? AND "memberprojects"."member_id" = 1 LIMIT 1  [["project_id", 1]]
=> #<Memberproject id: 1, member_id: 1, project_id: 1, priority: nil, flag: nil, created_at: "2015-05-14 07:25:50", updated_at: "2015-05-14 07:25:50">
irb(main):021:0> p
=> #<Project id: 1, name: "anken", created_at: "2015-05-14 07:25:12", updated_at: "2015-05-14 07:25:12">
irb(main):022:0> p.memberprojects.find_by(member_id: k.id)
  Memberproject Load (0.2ms)  SELECT  "memberprojects".* FROM "memberprojects"  WHERE "memberprojects"."project_id" = ? AND "memberprojects"."member_id" = 1 LIMIT 1  [["project_id", 1]]
=> #<Memberproject id: 1, member_id: 1, project_id: 1, priority: nil, flag: nil, created_at: "2015-05-14 07:25:50", updated_at: "2015-05-14 07:25:50">
irb(main):023:0> 
irb(main):024:0* 
irb(main):025:0* s = Member.find_by(name: "saburo")
  Member Load (0.2ms)  SELECT  "members".* FROM "members"  WHERE "members"."name" = 'saburo' LIMIT 1
=> #<Member id: 3, name: "saburo", created_at: "2015-05-14 07:24:39", updated_at: "2015-05-14 07:24:39">
irb(main):026:0> p.memberprojects.find_by(member_id: s.id)
  Memberproject Load (0.2ms)  SELECT  "memberprojects".* FROM "memberprojects"  WHERE "memberprojects"."project_id" = ? AND "memberprojects"."member_id" = 3 LIMIT 1  [["project_id", 1]]
=> nil
irb(main):027:0> j = Member.find_by(name: "jiro")
  Member Load (0.2ms)  SELECT  "members".* FROM "members"  WHERE "members"."name" = 'jiro' LIMIT 1
=> #<Member id: 2, name: "jiro", created_at: "2015-05-14 07:24:34", updated_at: "2015-05-14 07:24:34">
irb(main):028:0> 
irb(main):029:0* a = p.memberprojects.find_by(member_id: k.id)
  Memberproject Load (0.2ms)  SELECT  "memberprojects".* FROM "memberprojects"  WHERE "memberprojects"."project_id" = ? AND "memberprojects"."member_id" = 1 LIMIT 1  [["project_id", 1]]
=> #<Memberproject id: 1, member_id: 1, project_id: 1, priority: nil, flag: nil, created_at: "2015-05-14 07:25:50", updated_at: "2015-05-14 07:25:50">
irb(main):030:0> a.priority
=> nil
irb(main):031:0> a.priority = 1
=> 1
irb(main):032:0> a.priority
=> 1
irb(main):033:0> p.memberprojects.find_by(member_id: k.id)
  Memberproject Load (0.2ms)  SELECT  "memberprojects".* FROM "memberprojects"  WHERE "memberprojects"."project_id" = ? AND "memberprojects"."member_id" = 1 LIMIT 1  [["project_id", 1]]
=> #<Memberproject id: 1, member_id: 1, project_id: 1, priority: nil, flag: nil, created_at: "2015-05-14 07:25:50", updated_at: "2015-05-14 07:25:50">
irb(main):034:0> a.save
   (0.1ms)  begin transaction
  SQL (0.4ms)  UPDATE "memberprojects" SET "priority" = ?, "updated_at" = ? WHERE "memberprojects"."id" = 1  [["priority", 1], ["updated_at", "2015-05-14 07:31:02.103718"]]
   (2.1ms)  commit transaction
=> true
irb(main):035:0> p.memberprojects.find_by(member_id: k.id)
  Memberproject Load (0.2ms)  SELECT  "memberprojects".* FROM "memberprojects"  WHERE "memberprojects"."project_id" = ? AND "memberprojects"."member_id" = 1 LIMIT 1  [["project_id", 1]]
=> #<Memberproject id: 1, member_id: 1, project_id: 1, priority: 1, flag: nil, created_at: "2015-05-14 07:25:50", updated_at: "2015-05-14 07:31:02">
irb(main):036:0> p.memberprojects.find_by(member_id: k.id).priority
  Memberproject Load (0.2ms)  SELECT  "memberprojects".* FROM "memberprojects"  WHERE "memberprojects"."project_id" = ? AND "memberprojects"."member_id" = 1 LIMIT 1  [["project_id", 1]]
=> 1
irb(main):037:0> a = p.memberprojects.find_by(member_id: j.id)
  Memberproject Load (0.3ms)  SELECT  "memberprojects".* FROM "memberprojects"  WHERE "memberprojects"."project_id" = ? AND "memberprojects"."member_id" = 2 LIMIT 1  [["project_id", 1]]
=> #<Memberproject id: 2, member_id: 2, project_id: 1, priority: nil, flag: nil, created_at: "2015-05-14 07:25:53", updated_at: "2015-05-14 07:25:53">
irb(main):038:0> a.priority
=> nil
irb(main):039:0> a.priority = 2
=> 2
irb(main):040:0> 
irb(main):041:0* 
irb(main):042:0* a.save
   (0.1ms)  begin transaction
  SQL (0.4ms)  UPDATE "memberprojects" SET "priority" = ?, "updated_at" = ? WHERE "memberprojects"."id" = 2  [["priority", 2], ["updated_at", "2015-05-14 07:31:55.972051"]]
   (2.1ms)  commit transaction
=> true
irb(main):043:0> p.memberprojects
=> #<ActiveRecord::Associations::CollectionProxy [#<Memberproject id: 1, member_id: 1, project_id: 1, priority: nil, flag: nil, created_at: "2015-05-14 07:25:50", updated_at: "2015-05-14 07:25:50">, #<Memberproject id: 2, member_id: 2, project_id: 1, priority: nil, flag: nil, created_at: "2015-05-14 07:25:53", updated_at: "2015-05-14 07:25:53">]>
irb(main):044:0> 
irb(main):045:0* 
irb(main):046:0* p = Project.find(1)
  Project Load (0.2ms)  SELECT  "projects".* FROM "projects"  WHERE "projects"."id" = ? LIMIT 1  [["id", 1]]
=> #<Project id: 1, name: "anken", created_at: "2015-05-14 07:25:12", updated_at: "2015-05-14 07:25:12">
irb(main):047:0> p.memberprojects
  Memberproject Load (0.2ms)  SELECT "memberprojects".* FROM "memberprojects"  WHERE "memberprojects"."project_id" = ?  [["project_id", 1]]
=> #<ActiveRecord::Associations::CollectionProxy [#<Memberproject id: 1, member_id: 1, project_id: 1, priority: 1, flag: nil, created_at: "2015-05-14 07:25:50", updated_at: "2015-05-14 07:31:02">, #<Memberproject id: 2, member_id: 2, project_id: 1, priority: 2, flag: nil, created_at: "2015-05-14 07:25:53", updated_at: "2015-05-14 07:31:55">]>
irb(main):048:0> 
irb(main):049:0* 
irb(main):050:0* 
irb(main):051:0* p
=> #<Project id: 1, name: "anken", created_at: "2015-05-14 07:25:12", updated_at: "2015-05-14 07:25:12">
irb(main):052:0> p.members
  Member Load (0.2ms)  SELECT "members".* FROM "members" INNER JOIN "memberprojects" ON "members"."id" = "memberprojects"."member_id" WHERE "memberprojects"."project_id" = ?  [["project_id", 1]]
=> #<ActiveRecord::Associations::CollectionProxy [#<Member id: 1, name: "taro", created_at: "2015-05-14 07:24:28", updated_at: "2015-05-14 07:24:28">, #<Member id: 2, name: "jiro", created_at: "2015-05-14 07:24:34", updated_at: "2015-05-14 07:24:34">]>
irb(main):053:0> exit
MacBook-Pro:chukan kanbara$ 
```
