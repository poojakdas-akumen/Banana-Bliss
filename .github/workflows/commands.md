sudo apt update -y
sudo apt upgrade -y
sudo apt install nginx -y
sudo mkdir -p /var/www/banana-bliss
sudo chown -R azureuser:azureuser /var/www/banana-bliss
sudo chmod -R 755 /var/www/banana-bliss
sudo nano /etc/nginx/sites-available/banana-bliss
sudo ln -s /etc/nginx/sites-available/banana-bliss /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
sudo systemctl status nginx
curl http://localhost/health
curl http://YOUR_VM_PUBLIC_IP/health