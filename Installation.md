* Extract the downloaded archive into Roundcube’s plugin directory `<roundcube>/plugins/` and rename it to `pictures`.
* copy config.inc.php.dist to `config.inc.php`
* change `$config['pictures_path']` and `$config['thumb_path']`. This defines, where the photos for your gallery are stored. The second path, is where the tumbnails are stored. You can use the '%u' variable to complete the path with the current username. All paths should be read and writeable by the webserver user (www-data)
* you can specify folders and images you didn't want to see in your gallery in the option $config['skip_objects']
* Activate the plugin in /config/config.inc.php in the way that you add it to the active plugins array, like `$config['plugins'] = array('pictures');`