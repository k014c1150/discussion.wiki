id　int プライマリキー<br>
ROOM_NAME 文字列　初期値null<br>
ROOM_STATE 文字列　初期値NULL<br>
ROOM_TYPE int    初期値null<br>
ROOM_MEMBER int 初期値null 現在のルーム人数<br> 
ROOM_MEMBER_CAP int 初期値null ルーム人数上限<br>

_Todo:どのユーザーがどの部屋にいるか、の判別はどうするか_

create　database db;<br>
use db;<br>
ユーザ名<br>
create table user(id int primary key auto_increment, name char(20),active_room_id int);<br>
ルーム情報<br>
create table room(id int primary key auto_increment,ROOM_NAME char(20), ROOM_STATE bool,ROOM_TYPE int,ROOM_MEMBER int,ROOM_MEMBER_CAP int);
<br>
<br>
DBの構造<br>
ルーム
<table>
 <tr>
  <td>
   Field
  </td>
  <td>
   Type
  </td>
  <td>
   Null
  </td>
  <td>
   Key
  </td>
  <td>
   Default
  </td>
  <td>
   Extra
  </td>
 </tr>
 <tr>
  <td>
   id
  </td>
  <td>
   int(11)
  </td>
  <td>
   NO
  </td>
  <td>
   PRI
  </td>
  <td>
   NULL
  </td>
  <td>
   auto_increment
  </td>
 </tr>
 <tr>
  <td>
   ROOM_NAME
  </td>
  <td>
   char(20)
  </td>
  <td>
   YES
  </td>
  <td>
   
  </td>
  <td>
   NULL
  </td>
  <td>
   
  </td>
 </tr>
 <tr>
  <td>
   ROOM_STATE
  </td>
  <td>
   tinyint(1)
  </td>
  <td>
   YES
  </td>
  <td>
   
  </td>
  <td>
   NULL
  </td>
  <td>
   
  </td
 </tr>
 <tr>
  <td>
   ROOM_TYPE
  </td>
  <td>
   int(11)
  </td>
  <td>
   YES
  </td>
  <td>
   
  </td>
  <td>
   NULL
  </td>
  <td>
   
  </td>
 </tr>
 <tr>
  <td>
   ROOM_MEMBER
  </td>
  <td>
   int(11)
  </td>
  <td>
   YES
  </td>
  <td>
   
  </td>
  <td>
   NULL
  </td>
  <td>
   
  </td>
 </tr>
 <tr>
  <td>
   ROOM_MEMBER_CAP
  </td>
  <td>
   int(11)
  </td>
  <td>
   YES
  </td>
  <td>
   
  </td>
  <td>
   NULL
  </td>
  <td>
   
  </td>
 </tr>
</table>
<br>
user
<table>
 <tr>
  <td>
   Field
  </td>
  <td>
   Type
  </td>
  <td>
   Null
  </td>
  <td>
   Key
  </td>
  <td>
   Default
  </td>
  <td>
   Extra
  </td>
 </tr>
 <tr>
  <td>
   id
  </td>
  <td>
   int(11)
  </td>
  <td>
   NO
  </td>
  <td>
   PRI
  </td>
  <td>
   NULL
  </td>
  <td>
   auto_increment
  </td>
 </tr>
 <tr>
  <td>
   name
  </td>
  <td>
   char(20)
  </td>
  <td>
   YES
  </td>
  <td>
   
  </td>
  <td>
   NULL
  </td>
  <td>
   
  </td>
 </tr>
 <tr>
  <td>
   active_room_id
  </td>
  <td>
   int(11)
  </td>
  <td>
   YES
  </td>
  <td>
   
  </td>
  <td>
   NULL
  </td>
  <td>
   
  </td>
 </tr>
</table>
<br>
show databases; show tables;で確認できる<br>

ルームでのユーザ名　未使用<br>
create table user2(id int primary key, name1 char(20), name2 char(20) , name3 char(20) , name4 char(20) , name5 char(20))<br>

ルームデータサンプル(コピーしてロビー確認やメインの画面の時に使って)<br>
INSERT INTO room(ROOM_NAME,ROOM_STATE,ROOM_TYPE,ROOM_MEMBER,ROOM_MEMBER_CAP) VALUES("testroom1",true,2,0,5);
