# Stealing Files from the Web Server
- Using the misconfigured nginx alias vulnerability, we were able to simulate a path traversal attack against the nginx server. 
- Using the URL, http://10.0.17.111/website, we can access the webpage, but using the URL, http://10.0.17.111/website../secrets/zabijah.conf, we can traverse back one step in the directory structure and access/download the zabijah.conf file. The screenshot below shows successful directory traversal to download the zabijah.conf file.

The screenshot below shows that the zabijah.conf file was downloaded. There is no webpage to load, so nginx loads the previous page, making it difficult to show the URL leading to zabijah.conf

![image](https://user-images.githubusercontent.com/70924115/235405208-254e1fd8-bdda-4a24-8d59-28d47eea8702.png)


The screenshot below shows the index.html file in the secrets folder, which is accessible through directory traveral

![image](https://user-images.githubusercontent.com/70924115/235405084-0f355538-132f-41a8-af76-12f3c586ef5b.png)
