# Работа с git  

Начинать отсюда: try.github.io;  
Затем: http://git-scm.com/book/ru/v1  
  основные параграфы: 1.3, 1.4, 2.2, 3.1, 3.2 

Кратко:   
1. $ git config --global user.name "<твоё имя латиницей>"  
2. $ git config --global user.email <электронная почта>  
3. $ cd <папка, в которой будет проект>  
4. $ git clone "https://github.com/aandranikk/cheating" <[можно добавить название папки]>  
5. $ cd <папка проекта: cheating (по-умолчанию) или назв. папки из п.4>  
6. $ git checkout -b <название ветки>  
7. работаешь над проектом; если добавляешь новые файлы: $ git add "<название файла>"  
8. что-то заработало, и хочется это зафиксировать?: $ git commit -m "<кратко опиши, что сделано>"  
9. всё протестировал - всё работает?:   
     $ git checkout master  
     $ git merge <название ветки>  
9. точно всё протестировал - точно всё работает?:  
     $ git remote add origin https://github.com/aandranikk/cheating  
     $ git push -u origin master    
но, конечно, лучше будет сделать так, как написано здесь "3.5 Ветвление в Git - Удалённые ветки" 

# Информация по проекту

AbstractDataManager