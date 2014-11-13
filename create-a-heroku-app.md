1. `ssh-keygen -t rsa -C "your_email@yourdomain.com" -f "path_of_id_rsa"` Windows上需要把生成的文件copy到git目录下的.ssh目录中
2. `heroku login`
3. `heroku keys:add` 如果已经存在key则应先 `heroku keys:clear`
4. `heroku create`
5. `git push heroku master`