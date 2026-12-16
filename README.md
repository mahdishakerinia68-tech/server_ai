# ServerYar AI - نسخه ۱

## نصب پنل (VPS اوبونتو)
1. رکورد A دامنه را به IP سرور بدهید و پورت‌های 80 و 443 را باز کنید.
2. `curl -fsSL https://get.docker.com | sh`
3. از کامپیوتر خود: `scp ServerYar-AI.zip root@IP:/root/`
4. روی سرور: `apt install -y unzip && unzip ServerYar-AI.zip && cd ServerYar-AI`
5. `cp .env.example .env && nano .env`
6. `docker compose up -d --build`
7. آدرس https://دامنه را باز کنید. لاگ: `docker compose logs -f app`

## نصب Agent روی هر سرور
فایل monitoring/agent.py را در /opt/ بگذارید، سپس:

    apt install -y python3-psutil python3-httpx
    cat > /etc/systemd/system/serveryar.service <<E
    [Service]
    Environment=PANEL_URL=https://panel.example.com AGENT_TOKEN=توکن_پنل
    ExecStart=/usr/bin/python3 /opt/agent.py
    Restart=always
    DynamicUser=yes
    [Install]
    WantedBy=multi-user.target
    E
    systemctl enable --now serveryar

## تست
    pip install -r backend/requirements.txt pytest
    python -m pytest tests

## تلگرام
توکن را از @BotFather بگیرید. TELEGRAM_CHAT_ID شناسه عددی خودتان است. دستور /status وضعیت را می‌دهد و هر متن دیگر به دستیار می‌رود.

## ربات آپدیت
یک ربات جدا در BotFather بسازید. روی سرور، داخل پوشه پروژه:

    cp updater/updater.py /opt/serveryar-updater.py
    cp updater/serveryar-updater.service /etc/systemd/system/
    nano /etc/serveryar-updater.env      # UPDATE_BOT_TOKEN=... و ADMIN_ID=...
    chmod 600 /etc/serveryar-updater.env
    systemctl daemon-reload && systemctl enable --now serveryar-updater

زیپ را به ربات بفرستید و سپس /apply. فایل .env و دیتابیس تغییر نمی‌کنند.
کد داخل زیپ با دسترسی کامل روی سرور اجرا می‌شود؛ فقط زیپ مطمئن بفرستید.
