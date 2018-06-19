develop branch: latest commit
自动发布到 repo：https://github.com/steemgg/ui-dev
域名绑定为：https://ui-dev.steemgg.com（已绑定到如上repo）
API服务器为：https://api-dev.steemgg.com 

master branch: latest commit
自动发布到 repo：https://github.com/steemgg/ui-staging
域名绑定为：https://ui-staging.steemgg.com （已绑定到如上repo）
API服务器为：https://api-staging.steemgg.com

prod环境就不需要自动发布了，而是等staging环境测试没问题后，master branch打tag，再人工触发travis发布
prod环境：
master branch: based on tag (stable)
手工触发travis发布到repo: https://github.com/steemgg/ui-prod
域名绑定为：https://steemgg.com（已绑定到如上repo）
API服务器为：https://api.steemgg.com 