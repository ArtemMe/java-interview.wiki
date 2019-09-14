# Как удалить одинаковые записи:    
delete from public.history h where ctid in (select ctid from public.history where id = 6 limit 4);     

ctid - это физический id записи в бд.