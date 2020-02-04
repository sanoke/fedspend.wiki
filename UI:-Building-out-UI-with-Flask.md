[TO DO]

## 5 - Move local Python and HTML/CSS/JS scripts to EC2

## 6 - Restart webserver
Remember to do this anytime there's a change to the Flask app!
```bash
sudo apachectl restart
```

*[Hint] If the webpage is rendering weird, can check the error log at `/var/log/apache2/error.log`.*