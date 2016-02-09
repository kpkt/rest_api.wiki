# 2. Wujud Pangkalan Data MySQL dan Tables
Kebiasaannya, pembangun akan menggunakan phpmyadmin sebagai antaramuka pangkalan data MySQL.
Skrip _queries_ dibawah untuk menghasilkan pangkalan data dan table. Dalam tutorial ini, hanya 1 table diwujudkan iaitu table '_users_'

```php
--
-- Database: `db_api`
--
CREATE DATABASE IF NOT EXISTS db_api;

-- --------------------------------------------------------

--
-- Table structure for table `users`
--

CREATE TABLE IF NOT EXISTS `users` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(255) DEFAULT NULL,
  `email` varchar(255) DEFAULT NULL,
  `phone` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB  DEFAULT CHARSET=latin1 AUTO_INCREMENT=21 ;


-- 
-- Dumping data for table `users`
-- 

INSERT INTO `users` VALUES (1, 'Nur Azyani bin Abdul Manaf','azyani@gmail.com','0113456789');
INSERT INTO `users` VALUES (2, 'Nurul Annisa Anuar','annisa@gmail.com','0123456789');
INSERT INTO `users` VALUES (3, 'Saifullah Poniman','saifullah@gmail.com','0133456789');
INSERT INTO `users` VALUES (4, 'Mohd Salleh Daim','salled.daim@gmail.com','0143456789');

```