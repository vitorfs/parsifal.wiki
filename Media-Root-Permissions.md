$ chown -R nobody:nogroup media

$ find media -type f -exec chmod 660 {} +

$ find media -type d -exec chmod 755 {} +