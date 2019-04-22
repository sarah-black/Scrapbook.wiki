## Below is the SQL code user to create the above diagram
_Note the inclusion of the key names and identifiers: I found this to be somewhat helpful with keeping track of relationships_


CREATE TABLE `user`
(
 `userID`         int(11) NOT NULL AUTO_INCREMENT ,
 `username`       varchar(20) NOT NULL ,
 `password`       varchar(60) GENERATED ALWAYS AS (AUTO_INCREMENT) STORED ,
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
KEY `fkIdx_1` (`userID_1`),
CONSTRAINT `FK_UserRelation1` FOREIGN KEY `fkIdx_1` (`userID_1`) REFERENCES `user` (`userID`),
KEY `fkIdx_2` (`userID_2`),
CONSTRAINT `FK_UserRelation2` FOREIGN KEY `fkIdx_2` (`userID_2`) REFERENCES `user` (`userID`)
);
CREATE TABLE `post`
(
 `post_id` int(11) NOT NULL AUTO_INCREMENT ,
 `userID`  int(11) NOT NULL ,
PRIMARY KEY (`post_id`),
KEY `fkIdx_3` (`userID`),
CONSTRAINT `FK_90` FOREIGN KEY `fkIdx_3` (`userID`) REFERENCES `user` (`userID`)
);

CREATE TABLE `comment`
(
 `comment_id` int(11) NOT NULL AUTO_INCREMENT ,
 `post_id`    int(11) NOT NULL ,
 `content`    varchar(200) NOT NULL ,
PRIMARY KEY (`comment_id`, `post_id`),
KEY `fkIdx_4` (`post_id`),
CONSTRAINT `FK_UserComment` FOREIGN KEY `fkIdx_4` (`post_id`) REFERENCES `post` (`post_id`)
);

CREATE TABLE `post_photo`
(
 `photo_id`   int(11) NOT NULL AUTO_INCREMENT ,
 `caption`    varchar(200) NOT NULL ,
 `image_file` varchar(200) NOT NULL ,
 `post_id`    int(11) NOT NULL ,
PRIMARY KEY (`photo_id`, `post_id`),
KEY `fkIdx_7` (`post_id`),
CONSTRAINT `FK_photoPost` FOREIGN KEY `fkIdx_7` (`post_id`) REFERENCES `post` (`post_id`)
);

CREATE TABLE `post_event`
(
 `event_id`    int(11) NOT NULL AUTO_INCREMENT ,
 `location`    varchar(200) NOT NULL ,
 `description` varchar(500) NOT NULL ,
 `date`        varchar(20) NOT NULL ,
 `time`        varchar(10) NOT NULL ,
 `host`        varchar(200) NOT NULL ,
 `post_id`     int(11) NOT NULL ,
PRIMARY KEY (`event_id`, `post_id`),
KEY `fkIdx_8` (`post_id`),
CONSTRAINT `FK_eventPost` FOREIGN KEY `fkIdx_8` (`post_id`) REFERENCES `post` (`post_id`)
);

CREATE TABLE `post_text`
(
 `text_id` int(11) NOT NULL AUTO_INCREMENT ,
 `content` varchar(500) ,
 `post_id` int(11) NOT NULL ,
PRIMARY KEY (`text_id`, `post_id`),
KEY `fkIdx_9` (`post_id`),
CONSTRAINT `FK_textPost` FOREIGN KEY `fkIdx_9` (`post_id`) REFERENCES `post` (`post_id`)
);