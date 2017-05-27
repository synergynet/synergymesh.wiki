SynergyMesh can be run off any webhost as at its core it is simply HTML and JavaScript. Getting the apps to work is as easy as copying the contents from a [release](https://github.com/jamcnaughton/SynergyMesh/releases) and placing it on a server's web folder (it is also possible to use the source code in place of a release). 

Apps can then be accessed through their URLs which should follow this structure: ```<host_name>/SynergyMesh/apps/<app_name>/web/student``` (Note: some apps may have a teacher version which is available at the same URL but with _/student_ replaced with _/teacher_).

For networking to work between apps, the server running SynergyMesh will need to support PHP and MySQL. A ```synergymesh``` schema will need to exist in this database with a ```messages``` table. The following SQL can be used to set this up:
```
CREATE DATABASE `synergymesh` /*!40100 DEFAULT CHARACTER SET utf8 */;
CREATE TABLE `messages` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `app` varchar(45) DEFAULT NULL,
  `message` longtext,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=22 DEFAULT CHARSET=utf8;
```
The settings for the connection to the database (such as the user id and password) can be set in: ```config/db.ini```