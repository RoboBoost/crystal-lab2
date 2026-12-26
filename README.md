[README.txt](https://github.com/user-attachments/files/36876397/README.txt)
КРИСТАЛОГРАД: як викласти гру

1. Завантажте index.html на хостинг (Netlify Drop, GitHub Pages тощо). Гра вже працює: профіль з ім’ям і PIN зберігається на пристрої гравця.
   PIN тут лише розділяє профілі на одному телефоні, це не захист.

2. Щоб були справжні акаунти й прогрес між пристроями (Firebase):
   а) console.firebase.google.com -> Create project.
   б) Build -> Authentication -> увімкніть Email/Password і Google.
   в) Authentication -> Settings -> Authorized domains: додайте адресу свого сайту.
   г) Build -> Firestore Database -> Create database, у вкладці Rules вставте:

      rules_version = '2';
      service cloud.firestore {
        match /databases/{database}/documents {
          match /users/{uid} {
            allow read, write: if request.auth != null && request.auth.uid == uid;
          }
        }
      }

   д) Project settings -> Your apps -> Web app. Скопіюйте apiKey, authDomain, projectId, appId
      у рядок const FIREBASE={...} в index.html.

   Прогрес зберігає сам гравець зі свого браузера, тому монети можна підробити.
   Для таблиці лідерів чи призів потрібна перевірка на сервері.

3. Фото кристалів (необов’язково): покладіть поруч папку img з файлами
   ruby.jpg spinel.jpg yag.jpg sto.jpg forst.jpg ndyag.jpg lsco.jpg sro.jpg
   Використовуйте лише фото, на які маєте право (свої або з вільною ліцензією, з підписом автора).

4. На телефоні: відкрийте сайт -> меню браузера -> «Додати на головний екран».
