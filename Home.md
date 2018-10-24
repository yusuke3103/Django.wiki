1. Create Project Directory<BR>
`$ mkdir Django`<BR>

2. Create Virtual Environment<BR>
`$ cd Django`<BR>
`$ python -m venv .`<BR>

3. Create Django Project<BR>
`$ django-admin startproject myapp .`<BR>

4. Edit Setting<BR>
`$ vim myapp/settings.py`<BR>
> LANGUAGE_CODE = 'ja'<BR>
> TIME_ZONE = 'Asia/Tokyo'<BR>
> USE_TZ = False<BR>

5. DB Migrate<BR>
`$ python manage.py migrate`<BR>

6. Start Server<BR>
`$ python manage.py rumserver`<BR>
