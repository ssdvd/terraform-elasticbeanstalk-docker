FROM python:3

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /home/ubuntu/tcc

COPY . /home/ubuntu/tcc/

RUN pip install -r requirements.txt 

# O host do Elastic Beanstalk só existe depois da criação do ambiente; a chave secreta
# deve vir das variáveis do ambiente (DJANGO_SECRET_KEY) no Beanstalk, nunca do código.
ENV DJANGO_ALLOWED_HOSTS=*

RUN python manage.py migrate

RUN python manage.py loaddata clientes.json

ENTRYPOINT python manage.py runserver 0.0.0.0:8000

EXPOSE 8000