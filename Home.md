peopleテーブル people  
ID:id int pk/autoIncreament  
名前：name varchar(255) not null  
携帯：phone varchar(255) not null  
誕生日：birthday data not null  
住所：address varchar（255）not null  
性別：gender int not null  
写真：photo vachar(255) not null   
自己PR：promotion longtext  
志望動機：motivation longtext  
作成時間:created_at timestamp  
更新時間:updated_at timestamp  
ソフト削除:deleted_at timestamp  
rememberToken();  

学歴テーブル　study_history  
ID:id int pk/autoIncreament  
人物ID:person_id int not null fk(people 'id')  
開始年月：start_at data not null  
終了年月：end_at data not null  
内容：event vachar(255) not null  
作成時間:created_at timestamp  
更新時間:updated_at timestamp  
ソフト削除:deleted_at timestamp  


職歴テーブル　work_history  
ID:id int pk/autoIncreament  
人物ID:person_id int not null fk(people 'id')  
開始年月：start_at data not null  
終了年月：end_at data not null  
内容：event vachar(255) not null  
作成時間:created_at timestamp  
更新時間:updated_at timestamp  
ソフト削除:deleted_at timestamp  


資格テーブル　qualification  
ID:id int pk/autoIncreament  
人物ID:person_id int not null fk(people 'id')  
内容：event vachar(255) not null  
作成時間:created_at timestamp  
更新時間:updated_at timestamp  
ソフト削除:deleted_at timestamp  
