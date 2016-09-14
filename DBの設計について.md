id　int プライマリキー<br>
ROOM_NAME 文字列　初期値null<br>
ROOM_STATE 文字列　初期値NULL<br>
ROOM_TYPE int    初期値null<br>
ROOM_MEMBER 文字列配列　初期値NULL<br>

create　database db;<br>
use db;<br>
ユーザ名<br>
create table user(id int primary key, name char(20));<br>
ルーム情報<br>
create table room(id int primary key,ROOM_NAME char(20), ROOM_STATE char(20),ROOM_TYPE int, ROOM_NUMBER char(20));<br>

show databases; show tables;で確認できる<br>

ルームでのユーザ名　未使用<br>
create table user2(id int primary key, name1 char(20), name2 char(20) , name3 char(20) , name4 char(20) , name5 char(20))<br>
