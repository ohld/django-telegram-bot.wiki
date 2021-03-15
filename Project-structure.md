<!DOCTYPE html>
<html>
<body>
	<h1>django-telegram-bot</h1><p>
	├── docker-compose.yml<br>
	├── Dockerfile<br>
	├── Procfile <i><b>processes to run</b></i><br>
	├── DOKKU_SCALE <i><b>number of executors to run</b></i><br> 
	├── LICENSE<br>
	├── manage.py<br>
	├── README.md<br>
	├── requirements.txt <i><b>libraries to install</b></i><br>
	├── run_pooling.py <i><b>run telegram-bot for local testing</b></i><br>
	├── runtime.txt<br>
	├── <i>dtb/</i><br>
	│   ├── asgi.py<br>
	│   ├── celery.py <i><b>configuring celery</b></i><br>
	│   ├── settings.py<br>
	│   ├── <i>static/</i><br>
	│   ├── urls.py<br>
	│   └── wsgi.py<br>
	└── <i>tgbot</i>/<br>
	&nbsp;&nbsp;&nbsp; ├── admin.py <i><b>describes models for django-admin</b></i><br>
	&nbsp;&nbsp;&nbsp; ├── apps.py<br>
	&nbsp;&nbsp;&nbsp; ├── forms.py<br>
	&nbsp;&nbsp;&nbsp; ├── <i>handlers/</i><br>
	&nbsp;&nbsp;&nbsp; │   ├── admin.py <i><b>commands for admins in telegram-bot</b></i><br>
	&nbsp;&nbsp;&nbsp; │   ├── commands.py <i><b>commands for users in telegram-bot</b></i><br>
	&nbsp;&nbsp;&nbsp; │   ├── dispatcher.py <i><b>things to launch</b></i><br>
	&nbsp;&nbsp;&nbsp; │   ├── files.py <i><b>functions to handle files</b></i><br>
	&nbsp;&nbsp;&nbsp; │   ├── handlers.py <i><b>functions to handle pressed buttons in telegram-bot</b></i><br>
	&nbsp;&nbsp;&nbsp; │   ├── keyboard_utils.py <i><b>functions to make keyboards</b></i><br>
	&nbsp;&nbsp;&nbsp; │   ├── location.py <i><b>handle locations</b></i><br>
	&nbsp;&nbsp;&nbsp; │   ├── manage_data.py <i><b>data for callback_data in InlineKeyboardButton</b></i><br>
	&nbsp;&nbsp;&nbsp; │   ├── static_text.py<br>
	&nbsp;&nbsp;&nbsp; │   └── utils.py <i><b>functions for handlers, commands, etc.</b></i><br>
	&nbsp;&nbsp;&nbsp; ├── <i>migrations/</i> <i><b>django migrations</b></i><br>
	&nbsp;&nbsp;&nbsp; ├── models.py<br>
	&nbsp;&nbsp;&nbsp; ├── tasks.py <i><b>celery tasks</b></i><br>
	&nbsp;&nbsp;&nbsp; ├── <i>templates/</i><br>
	&nbsp;&nbsp;&nbsp; │   └── admin<br>
	&nbsp;&nbsp;&nbsp; │   &nbsp;&nbsp;&nbsp; └── broadcast_message.html <i><b>custom page for broadcasting</b></i><br>
	&nbsp;&nbsp;&nbsp; ├── urls.py<br>
	&nbsp;&nbsp;&nbsp; ├── utils.py<br>
	&nbsp;&nbsp;&nbsp; └── views.py<br>
	</p>
</body>
</html>
