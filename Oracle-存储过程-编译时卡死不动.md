一 , 找到之前调试的存储过程 名称，使用一下语句找到 sid
    select va.sid,va.OBJECT from v$access va where object like 'SP_%'   
   
二 、拿到sid之后，去 v$session视图 去查询 sid,serial#
    SELECT SID,SERIAL#,PADDR FROM V$SESSION WHERE SID= 140

三、拿到 sid,serial# 之后就简单了，直接杀死 session，存储过程就可以重新编译了
   alter system kill session '140,10555'