## Инструкция
### Общая часть
1.  Откройте в текстовом редакторе файл **win_scr.bat** для Windows или **unix_scr.sh** для Linux.
    
2.  Измените значения переменных:
		-  `TRIK_DIR`-- путь к папке, куда установлена TRIK Studio 
		-  `PROJECT_PATH` -- путь к файлу проекта (*.qrs*) студии
		
![](https://lh3.googleusercontent.com/ATEDZlJLc6_npGYUmtb7nLhwsN85miXczrJ52WU4KqlzDXU-24t2d5uS07X5OJnyWFTCcgBolym1XqeJMQOgFvmuZ_wf2gPsxzghexvU_Vrc4khn-QSLvf0xZ3lbu5WyTIvk3ks5)

### Для Sublime Text:

1. Откройте Sublime Text.
 
2.  Выберите *Tools->Build System->New Build System*.
    
3.  Откроется окно с текстовым файлом. В нем необходимо все стереть и вставить вместо этого следующий код:
```json
{
"cmd": ["D:\\TRIK\\win_scr.bat", "$file"],
"selector": "source.js"
}
```
4. В зависимости от вашей операционной системы отредактируйте этот файл:
	- Для Linux необходимо подставить свой путь к файлу **unix_scr.sh** вместо указанного в коде.
	Например: 
	`"cmd": ["/home/admin/Desktop/unix_scr.sh", "$file"],`
	- Для Windows необходимо подставить свой путь к файлу **win_scr.bat** вместо указанного в коде.
	Например: 
	`"cmd": ["D:\\Bob\\win_scr.bat", "$file"],`
	
![enter image description here](https://i.ibb.co/t2xhJyp/Ud1l-Jb-TU-7k.jpg)

6.  Cохраните этот текстовый файл в предлагаемой директории (*<папка с системными файлами>\Sublime Text 3\Packages\User*) под именем **TRIK.sublime-build**.
    
7.  Откройте ваш исходный javascript код в Sublime Text. Для его запуска достаточно нажать *Tools->Build* или соответствующую комбинацию клавиш (Ctrl+B).

### Для VSCode:

1. Создайте папку, в которой будет находится файл с исходным javascript кодом.

2. Откройте эту папку в VSCode c помощью *File->Open Folder*.

3. Вызовите *Terminal->Configure Tasks*.

4.  Если ранее задач не было, то выберите в выпадающем меню *Create tasks.json file from template -> Others*. Откроется файл **tasks.json**. (Если tasks были созданы ранее, он откроется сразу после пункта 3).
    
7.  Удалите всё из этого файла и вставьте данный код:
    
```json
{
"version": "2.0.0",
	"tasks": [ {
		"label": "Run TRIK 2D model",
		"type": "shell",
		"command": "/home/adminlinux/Desktop/unix_scr.sh 2.js",
		"windows": {
			"command": "C:\\Users\\andre\\win_scr.bat say.js"
		},
		"group": "test",
		"presentation": {
			"reveal": "always",
			"panel": "new"
		}
	}]
}
```

8. В зависимости от вашей операционной системы отредактируйте **tasks.json**:
	- Для Linux необходимо в строке соответствующей полю `"command"`  указать путь к отредактированному **unix_scr.sh** и через пробел указать файл вашего исходного кода. Данный файл должен находится в папке которую мы открыли с помощью VSCode.
	Например:
	`"command":  "/home/admin/Desktop/unix_scr.sh myScript.js"`
	- Для Windows необходимо в строке соответствующей полю `"windows": { "command"`  указать путь к отредактированному **win_scr.bat** и через пробел указать файл вашего исходного кода. Данный файл должен находится в папке которую мы открыли с помощью VSCode.
	Например:
	`"command":  "D:\\Bob\\win_scr.bat myScript.js"`
	
![Пояснение в скриншоте](https://i.ibb.co/SvGs7Q2/s-Ii8-Zg-ZJP30.jpg)

7.  Сохраните файл **tasks.json**.
    
8.  Теперь при нажатии *Terminal->Run Task…* в выпадающем меню выбираем Run TRIK 2D model чтобы запустить ваш javascript код.
