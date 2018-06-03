Leafpub is developed and tested on Apache, but there's nothing stopping you from using another web server. [NGINX](https://www.nginx.com/) is a popular alternative 

Here's a sample config that will get you up and running in no time, courtesy of [@calmdev](https://github.com/calmdev):

<pre>server {
  listen                <span class="pl-k">*</span>:80<span class="pl-k">;</span>
  server_name           _example.com_<span class="pl-k">;</span>
  access_log            _/path/to/example.com_.access.log<span class="pl-k">;</span>
  error_log             _/path/to/example.com_.error.log<span class="pl-k">;</span>

  location / {
    root  _/path/to/example.com/app_<span class="pl-k">;</span>
    try_files  <span class="pl-smi">$uri</span>  <span class="pl-smi">$uri</span>/  /index.php<span class="pl-k">?</span><span class="pl-smi">$args</span><span class="pl-k">;</span>
    index index.php<span class="pl-k">;</span>
  }

  location <span class="pl-k">~</span> /(backups) {
    deny all<span class="pl-k">;</span>
  }

  location <span class="pl-k">~</span> <span class="pl-cce">\.</span>php$ {
    root  _/path/to/example.com/app_<span class="pl-k">;</span>
    try_files  <span class="pl-smi">$uri</span>  <span class="pl-smi">$uri</span>/  /index.php<span class="pl-k">?</span><span class="pl-smi">$args</span><span class="pl-k">;</span>
    index  index.html index.htm index.php<span class="pl-k">;</span>

    fastcgi_param PATH_INFO <span class="pl-smi">$fastcgi_path_info</span><span class="pl-k">;</span>
    fastcgi_param PATH_TRANSLATED <span class="pl-smi">$document_root$fastcgi_path_info</span><span class="pl-k">;</span>
    fastcgi_param SCRIPT_FILENAME <span class="pl-smi">$document_root$fastcgi_script_name</span><span class="pl-k">;</span>

    fastcgi_pass 127.0.0.1:9000<span class="pl-k">;</span>
    fastcgi_index index.php<span class="pl-k">;</span>
    fastcgi_split_path_info ^(.+<span class="pl-cce">\.</span>php)(/.+)$<span class="pl-k">;</span>
    fastcgi_intercept_errors on<span class="pl-k">;</span>
    include fastcgi_params<span class="pl-k">;</span>
  }
}</pre>

Once you've setup NGINX, copy over your existing Leafpub site or run the installer as usual.

Need help getting things setup? Try asking on the [community forum](https://community.leafpub.org/)!