# راهنمای Failover — scheduler و WireGuard

<div dir="rtl">

وقتی ارتباط WireGuard با شرکت **قطع** شود، دو worker پایتون (`main_post.py` و `main_story.py`) به‌صورت خودکار اجرا می‌شوند.  
وقتی تونل **وصل** شود، workerها متوقف و پورت‌های VPN برای `api` و `session-manager` فعال می‌شوند.

</div>

---

## معماری

<div dir="rtl">

| حالت | تونل WG | scheduler | docker |
|------|---------|-----------|--------|
| عادی (شرکت وصل) | UP | `main_post` / `main_story` **متوقف** | `api` + `session-manager` روی IP وایرگارد (`172.20.1.2`) |
| failover (شرکت قطع) | DOWN | **در حال اجرا** | `api` روی `127.0.0.1:8000`، Kafka روی `127.0.0.1:9093` |

کانتینرهای `zookeeper`، `kafka`، `api`، `session-manager` همیشه بالا می‌مانند تا scheduler به Mongo، Kafka و API دسترسی داشته باشد.

</div>

---

## مسیرها

<div dir="ltr">

| مسیر | توضیح |
|------|--------|
| `/srv/docker-compose/fg-ins-crw/scheduler/` | کدهای `main_post.py`، `main_story.py`، `requirements.txt` |
| `/srv/docker-compose/fg-ins-crw/scheduler/scheduler.env` | متغیرهای محیطی (Ansible) |
| `/srv/docker-compose/fg-ins-crw/scheduler/.venv/` | virtualenv پایتون |
| `/usr/local/bin/wg-failover-controller` | اسکریپت مانیتور تونل |
| `/etc/systemd/system/wg-failover.service` | سرویس مانیتور |
| `/etc/systemd/system/failover-scheduler@.service` | واحد workerها |

</div>

---

## متغیرهای محیطی scheduler

<div dir="ltr">

```env
API_URL=http://127.0.0.1:8000
KAFKA_BOOTSTRAP_SERVERS=127.0.0.1:9093
MONGO_URI=mongodb://127.0.0.1:27017
SESSION_MANAGER_URL=http://127.0.0.1:8001
```

</div>

<div dir="rtl">

اگر کدهای پایتون نام متغیر دیگری می‌خوانند، در `inventory/host_vars/fg-crw-01.yml` یا `roles/failover/defaults/main.yml` تنظیم کنید.

</div>

---

## deploy با Ansible

<div dir="ltr">

```bash
# فقط failover
ansible-playbook fg-crw.yml --limit fg-crw-01 --tags failover

# app + failover
ansible-playbook fg-crw.yml --limit fg-crw-01 --tags "app,failover"
```

</div>

---

## بررسی روی سرور

<div dir="ltr">

```bash
# وضعیت مانیتور
systemctl status wg-failover.service
journalctl -u wg-failover.service -f

# وضعیت workerها
systemctl status failover-scheduler@main_post.service
systemctl status failover-scheduler@main_story.service

# وضعیت تونل
wg show wg1
ping -c 2 172.20.1.1

# وضعیت کانتینرها
cd /srv/docker-compose/fg-ins-crw
docker compose ps
```

</div>

---

## تشخیص قطع تونل

<div dir="rtl">

مانیتور هر ۱۵ ثانیه بررسی می‌کند:

1. interface `wg1` در حالت UP باشد
2. آخرین WireGuard handshake کمتر از ۱۲۰ ثانیه پیش باشد
3. ping به `172.20.1.1` (سرور شرکت) موفق باشد

برای جلوگیری از نوسان (flapping)، ۳ بار متوالی fail → حالت DOWN، ۲ بار success → حالت UP.

**بدون `PostUp` / `PreDown`:** قبلاً از hookهای WireGuard استفاده می‌شد، ولی `PostUp` سرویس `wg-failover` را restart می‌کرد و آن سرویس `After=wg-quick@wg1` داشت → **deadlock** و تونل بالا نمی‌آمد. الان فقط polling کافی است.

</div>

---

## اگر تونل با hookهای قدیمی پایین مانده

<div dir="ltr">

```bash
# حذف hookها از کانفیگ (Ansible هم این کار را می‌کند)
sudo sed -i '/ANSIBLE WG-FAILOVER HOOKS/,+3d' /etc/wireguard/wg1.conf
# یا دستی PostUp/PreDown را پاک کنید، سپس:
# اگر خطای `wg1 already exists` دیدید:
sudo wg-quick down wg1 2>/dev/null || true
sudo ip link delete wg1 2>/dev/null || true
sudo systemctl reset-failed wg-quick@wg1.service
sudo systemctl start wg-quick@wg1
sudo systemctl restart wg-failover
wg show wg1
```

</div>



---

## عیب‌یابی

<div dir="rtl">

| مشکل | بررسی |
|------|--------|
| تونل با Ansible قطع می‌شود | hookهای `PostUp`/`PreDown` قدیمی — حذف و `systemctl restart wg-quick@wg1` |
| worker اجرا نمی‌شود | `journalctl -u wg-failover` — آیا حالت `down` ثبت شده؟ |
| خطای pip / venv | وجود `scheduler/requirements.txt` روی سرور |
| Kafka وصل نمی‌شود | `127.0.0.1:9093` — listener مخصوص host |
| API در failover | `curl http://127.0.0.1:8000` |
| Mongo | `mongosh mongodb://127.0.0.1:27017` روی هاست |

</div>
