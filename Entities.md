* # User:
```js
{
  "id": "id",
  "username": "tina",
  "full_name": "Tina Kandelaki",
  "sex": "male",
  "birth": "2000-02-09T12:30:55.596Z",
  "email": "some@email.maybe",
  "tel": "+380959595959",
  "created_at": "2020-02-09T12:30:55.596Z",
  "updated_at": "2020-02-09T12:30:55.596Z",
  "location": {
    "lat": 48.9226,
    "lng": 24.7111,
    "country": "Ukraine",
    "city": "Ivano-Frankivsk",
    "address": "Stusa 1"
  },
  "role": "USER|MODERATOR|ADMIN",
  "prefer_field_name": "username"
}
```

* # Pet:
```js
{
  "id": "id",
  "name": "Волтер",
  "breed": "Jack Russell Terrier",
  "birth": "2017-02-09T12:30:55.596Z",
  "sex": "male",
  "sterilization": false,
  "character": "Дуже грайливий і милий песик. Любить проводити час з іншими собаками, дуже любить гратись з дітьми",
  "character_short": "😃",

  "avatars": Media[],
    
  "lifestory": [
    {
      "date": "2017-02-09T12:30:55.596Z",
      "title": "Його перший день народження"
    },
    {
      "date": "2017-05-09T12:30:55.596Z",
      "title": "Ми приютили його з вулиці"
    },
    {
      "date": "2017-09-09T12:30:55.596Z",
      "title": "Зробили вакцинацію проти бліх"
    },
    {
      "date": "2018-01-09T12:30:55.596Z",
      "title": "Знайшов для себе улюблену іграшку"
    }
  ],

  "vaccination": [
    {
      "done": true,
      "title": "Від бліх"
    },
    {
      "done": true,
      "title": "Від паразитів"
    },
    {
      "done": false,
      "title": "Від грибків"
    }
  ]
}
```

* # Fund:
```js
{
  "id": "id",

  "type": "ANIMAL|OTHER",
  
  "is_liked": true,

  "tags": ["Дім", "Сірка", "тварини", "безпритульні"],

  "likes": 2,
  "views": 12,

  "updated_at": "2020-02-09T12:30:55.596Z",
  "created_at": "2020-02-09T12:30:55.596Z",

  "title": "Збережемо тварин разом",
  "subtitle": "Збір грошей на допомогу безпритульним тваринам",
  "description": "Терміново шукаємо добрі руки 🤲🥰\nБадді підкинули під кафе біля самої траси!\nБіля нього були тільки залишки черствого хліба... 💔\nЗа що можна було покинути малюка напризволяще? 🥺\nВ чому він міг провинитися? Йому всього 2 місяці.\nЗараз буде проходити обробку від паразитів та вакцинацію 💉",

  "need_sum": 2000000,
  "curremt_sum": 350000,
  "currency": "₴",

  "location": {
    "lat": 48.9226,
    "lng": 24.7111,
    "short": "UA",
    "country": "Ukraine",
    "city": "Ivano-Frankivsk",
    "address": "Stusa 1"
  },

  "organization": {
    "id": "id",
    "name": "Дім Сірка",
    "phone": "+38 (093) 205-43-92",
    "avatar": "https://placeimg.com/30/30/tech",
    "head_id": "id",
    "head_name": "Tinaramisimuss el-de-la Kandelakinuskas",
    "head_avatar": "https://placeimg.com/50/50/people"
  },

  "avatars": Media[],

  "animal": Pet,

  "donators": Donator[],

  "documents": Media[],

  "media": Media[]
}
```

* # Organization:
```js
{
  "id": "id",

  "name": "Дім Сірка",

  "is_liked": false,
  
  "tags": ["Дім", "Сірка", "тварини", "безпритульні"],
  
  "likes": 2,
  "views": 12,

  "avatar": "https://placeimg.com/30/30/people",
  "avatar_big": "https://placeimg.com/300/300/people",

  "updated_at": "2020-02-09T12:30:55.596Z",
  "created_at": "2020-02-09T12:30:55.596Z",

  "title": "Організація Добра",
  "subtitle": "Організація Добра – благодійний фонд, який опікується долею безпритульних котиків та песиків. Пропонуємо вам відвідати наш притулок, який знаходиться у Львові, вул. Сахарова 3",
  "description": "Організація Добра – благодійний фонд, який опікується долею безпритульних котиків та песиків. Пропонуємо вам відвідати наш притулок, який знаходиться у Львові, вул. Сахарова 3 Організація Добра – благодійний фонд, який опікується долею безпритульних котиків та песиків.",
  
  "need_sum": 20000,
  "curremt_sum": 3500,
  "currency": "₴",
  
  "head": {
    "id": "id",
    "name": "Tinaramisimuss el-de-la Kandelakinuskas",
    "avatar": "https://placeimg.com/50/50/people",
    "avatar_big": "https://placeimg.com/50/50/people"
  },

  "contacts": [
    {
      "type": "phone",
      "title": "+38 (093) 455-32-12",
      "value": "+38 (093) 455-32-12"
    },
    {
      "type": "email",
      "title": "sergey.zastrow@gmail.com",
      "value": "sergey.zastrow@gmail.com"
    },
    {
      "type": "location",
      "title": "Львів, Україна",
      "value": "http://maps.google.com/?daddr=Львів,+Україна"
    },
    {
      "type": "telegram",
      "title": "Telegram",
      "value": "https://t.me/joinchat/AAAAAE9B8u_wO9d4NiJp3w"
    },
    {
      "type": "facebook",
      "title": "Facebook",
      "value": "https://www.facebook.com/groups/3544553825618540"
    },
    {
      "type": "viber",
      "title": "Viber",
      "value": "viber://forward?text=Check%20this%20out%3A%20%20https%3A%2F%2Fwww.viber.com%2Fblog%2F2017-06-25%2Finvite-friends-your-group-chat%2F"
    }
  ],

  "location": {
    "lat": 48.9226,
    "lng": 24.7111,
    "short": "UA",
    "country": "Ukraine",
    "city": "Ivano-Frankivsk",
    "address": "Stusa 1",
    "virtual_tour": "https://www.google.com/maps/embed?pb=!4v1584897060810!6m8!1m7!1skKRg7TofqDSsrkcJRbBDug!2m2!1d48.89874683261886!2d24.75621937486022!3f291.2976377703877!4f-17.03315422439765!5f0.7820865974627469",
    "map": "https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d20985.072890836364!2d24.74703549119322!3d48.8937812401519!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x4730c391910041fd%3A0x6a789a2223e12e2d!2sBo%20Dim%20Sirka%20.%20Prytulok!5e0!3m2!1sen!2sus!4v1584897512173!5m2!1sen!2sus"
  },

  "funds": [
    {
      "id": "id",
      "type": "animal",
      "title": "Допоможи Сірку",
      "city": "Львів",
      "currency": "₴",
      "need_sum": 20000,
      "curremt_sum": 3500
    }
  ],

  "news": News[],
  
  "avatars": Media[],

  "donators": Donator[],

  "documents": Media[],

  "media": Media[]
}
```

* # Donator:
```js
{
  "id": "id",
  "name": "Добра людина",
  "avatar": "https://placeimg.com/50/50/people",
  "amount": 5,
  "currency": "₴",
  "date": "2018-01-09T12:30:55.596Z"
}
```

* # Media:
```js
{
  "id": "id",
  "title": "Акція добра",
  "description": "Цю акцію ми провели 2019-го, літом, коли всі мали можливість",
  "src": "https://placeimg.com/300/300/people",
  "src_big": "https://placeimg.com/1000/1000/people"
}
```

* # News:
```js
{
   "id": "id1",
   "src": "https://placeimg.com/50/50/people",
   "likes": 3,
   "is_liked": true,
   "title": "Ми поставили нові будки і пофарбували їх",
   "subtitle": "Сьогодні була хороша погода і пара зайвих рук для того, щоб обладнати дім наших менших. Вини бігали навколо нас з цікавістю, напевне хотіли вже поскоріш побачити результат.",
   "created_at": "2020-04-04T12:30:55.596Z",
   "updated_at": "2020-04-04T12:30:55.596Z"
}
```

* # Comment:
```js
{
    "id": "id",
    "author.id": "author.id",
    "author.name": "Дивна дитина",
    "author.login": "nicole_kidman",
    "author.avatar": "https://placeimg.com/30/30/people",
    "comment": "Я не розумію цього. Чого світ такий жорсткий? Добре, що є люди, які роблять добрі справи!",
    "likes": 2,
    "reply_to": "",
    "created_at": "2020-02-06T09:50:59.178Z",
    "checked": false
}
```
