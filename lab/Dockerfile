FROM python:3.11-slim

# Добавляем метку
LABEL course.student="E3126"

# Устанавливаем рабочую директорию
WORKDIR /app

# Копируем файлы из папки lab в контейнер
COPY . .

# Создаем пользователя, папку /data для тома и даем права
RUN useradd -m appuser && mkdir -p /data && chown -R appuser:appuser /app /data

# Переключаемся на пользователя
USER appuser

# Открываем порт
EXPOSE 8000

# Команда запуска
CMD ["python", "app.py"]
