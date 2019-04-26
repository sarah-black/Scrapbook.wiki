CREATE TABLE `user`
(
 `userID`         int(11) NOT NULL AUTO_INCREMENT ,
 `username`       varchar(20) NOT NULL ,
 `password`       varchar(60) NOT NULL ,
 `birthday`       varchar(8) NOT NULL ,
 `email`          varchar(120) NOT NULL ,
 `name`           varchar(200) NOT NULL ,
 `phone_num`      varchar(25) ,
 `address`        varchar(200) ,
 `oauth_provider` varchar(45) ,
 `oauth_uid`      varchar(45) ,
PRIMARY KEY (`userID`)
);

CREATE TABLE `relationship`
(
 `userID_1`    int(11) NOT NULL ,
 `relation_id` int(15) NOT NULL AUTO_INCREMENT ,
 `userID_2`    int(11) NOT NULL ,
PRIMARY KEY (`relation_id`),
FOREIGN KEY (`userID_1`) REFERENCES `user` (`userID`),
FOREIGN KEY (`userID_2`) REFERENCES `user` (`userID`)
);

CREATE TABLE `post`
(
 `post_id`   int(11) NOT NULL AUTO_INCREMENT ,
 `content`    varchar(500) NOT NULL ,
 `image_file` varchar(200)  ,
 `userID`  int(11) NOT NULL,
 `location`    varchar(200)  ,
 `description` varchar(500)  ,
 `date`        varchar(20)  ,
 `time`        varchar(10)  ,
 `host`        varchar(200)  ,
PRIMARY KEY (`post_id`),
FOREIGN KEY (`userID`) REFERENCES `user` (`userID`)
);


CREATE TABLE `comment`
(
 `comment_id` int(11) NOT NULL AUTO_INCREMENT ,
 `content`    varchar(200) NOT NULL ,
 `post_id`   int(11) NOT NULL ,
PRIMARY KEY (`comment_id`),
FOREIGN KEY (`post_id`) REFERENCES `post` (`post_id`)
);