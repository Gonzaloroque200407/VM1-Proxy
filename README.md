# VM1 — Servidor Proxy Reverso (Nginx)

Esta VM é responsável por **expor o sistema para usuários externos** e rotear as requisições para as outras VMs internas.

---

## ⚙️ Funções
- Servidor **Nginx** atuando como **proxy reverso**.
- Redirecionamento configurado:
  - `/` → Frontend (VM2)
  - `/api` → Backend/API (VM2)
- Controla o acesso externo usando **rede NAT + Port Forward**.
- Firewall **UFW** habilitado para liberar apenas portas necessárias (80, 443, 22).

---

## 🛠 Tecnologias
- Ubuntu Server  
- **Nginx** (proxy reverso e servidor web)  
- **UFW** (firewall)

---

## 📂 Estrutura
/etc/nginx/sites-available/gkevents
/etc/nginx/sites-enabled/gkevents
/var/www/gkevents # pasta usada pelo Nginx

## 📌 Comandos úteis
### 🔧 Nginx
```bash
# Testar configuração do Nginx
sudo nginx -t

# Reiniciar serviço
sudo systemctl restart nginx

# Ver status
systemctl status nginx

# Log de erros
tail -n 50 /var/log/nginx/error.log

# Ver status do UFW
sudo ufw status

# Permitir portas HTTP/HTTPS
sudo ufw allow 80
sudo ufw allow 443

# Permitir SSH
sudo ufw allow 22

# Ativar firewall
sudo ufw enable
