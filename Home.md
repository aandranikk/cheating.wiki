# Работа с git  

Начинать отсюда: **try.github.io**;  
Затем: http://git-scm.com/book/ru/v1  (основные параграфы: **1.3, 1.4, 2.2, 3.1, 3.2**)  

***

**Кратко:**   
**1.** $ git config --global user.name "<твоё имя латиницей>"  
**2.** $ git config --global user.email <электронная почта>  
**3.** $ cd <папка, в которой будет проект>  
**4.** $ git clone "https://github.com/aandranikk/cheating" <[можно добавить название папки]>  
**5.** $ cd <папка проекта: cheating (по-умолчанию) или назв. папки из п.4>  
**6.** $ git checkout -b <название ветки>  
**7.** работаешь над проектом; если добавляешь новые файлы: $ git add "<название файла>"  
**8.** что-то заработало, и хочется это зафиксировать?: $ git commit -m "<кратко опиши, что сделано>"  
**9.** всё протестировал - всё работает?:   
     $ git checkout master  
     $ git merge <название ветки>  
**10.** точно всё протестировал - точно всё работает?:  
     $ git remote add origin https://github.com/aandranikk/cheating  
     $ git push -u origin master    
но, конечно, лучше будет сделать так, как написано здесь "3.5 Ветвление в Git - Удалённые ветки" 

# Информация по проекту

**Классы**:  
**AbstractDataManager** - интерфейс; запросы к реализациям используются для получения данных (с сервера, например)  
**FileDataManager** - реализация AbstractDataManager, работает с файловой системой  
**DataModel** - модель данных, наследуется от QStandardItemModel; содержит указатель на AbstractDataManager (`typedef QSharedPointer<AbstractDataManager> pAbstractDataManager`)  
**BackEnd** - обращения к этому классу делаются из qml; реализует всю логику  
**ImageProvider** - понятно

**Замена провайдера данных**:  
в файле backend.h в конструкторе:  
`BackEnd()  
        : m_dataManager(new FileDataManager(QDir::current().absolutePath() + "/FileDataManagerDir"))  
        , m_model(m_dataManager)  
    {}`  
заменить _FileDataManager(QDir::current().absolutePath() + "/FileDataManagerDir")_ на свою реализацию AbstractDataManager  
инициализация в BackEnd::run()  

***

_По коду раскиданы комментарии по возможным улучшениям. Если что-то из этого сделаешь, будет хорошо._