CREATE TABLE `user` (
 `id` int(11) NOT NULL,
 `username` varchar(20) NOT NULL,
 `email` varchar(120) NOT NULL,
 `password` varchar(60) NOT NULL,
 PRIMARY KEY (`id`),
 UNIQUE KEY `username` (`username`),
 UNIQUE KEY `email` (`email`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;


CREATE TABLE `post` (
 `id` int(11) NOT NULL,
 `title` varchar(100) NOT NULL,
 `date_posted` datetime NOT NULL,
 `content` text NOT NULL,
 `user_id` int(11) NOT NULL,
 PRIMARY KEY (`id`),
 KEY `user_id` (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;


CREATE TABLE `relationship` (
 `userID_1` int(11) NOT NULL,
 `relation_id` int(15) NOT NULL AUTO_INCREMENT,
 `userID_2` int(11) NOT NULL,
 PRIMARY KEY (`relation_id`),
 KEY `userID_1` (`userID_1`),
 KEY `userID_2` (`userID_2`),
 CONSTRAINT `relationship_ibfk_1` FOREIGN KEY (`userID_1`) REFERENCES `user` (`id`),
 CONSTRAINT `relationship_ibfk_2` FOREIGN KEY (`userID_2`) REFERENCES `user` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;


CREATE TABLE `comment` (
 `comment_id` int(11) NOT NULL AUTO_INCREMENT,
 `content` varchar(200) NOT NULL,
 `post_id` int(11) NOT NULL,
 PRIMARY KEY (`comment_id`),
 KEY `post_id` (`post_id`),
 CONSTRAINT `comment_ibfk_1` FOREIGN KEY (`post_id`) REFERENCES `post` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

