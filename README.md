# my_webapp_nodejs_ynh

Custom YunoHost webapp package adapted from [YunoHost-Apps/my_webapp_ynh](https://github.com/YunoHost-Apps/my_webapp_ynh) to host a Node.js application with SFTP access and a managed systemd service.

[![YunoHost](https://img.shields.io/badge/YunoHost-%3E%3D%2011.1-3B3B3B?style=flat-square&logo=yunohost&logoColor=white)](https://yunohost.org/)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)](https://github.com/jukefr/my_webapp_nodejs_ynh/blob/main/LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/cmoswipe)

## Requirements

- YunoHost `>= 11.1.19`

## Installation and usage

1. Install the package on your YunoHost server:
   ```bash
   sudo yunohost app install https://github.com/jukefr/my_webapp_nodejs_ynh
   ```
2. Copy your Node.js project into the app directory over SFTP.
3. Start the YunoHost service for the app.

## License

GPL-3.0-only (following upstream `my_webapp_ynh`). See [LICENSE](./LICENSE).
