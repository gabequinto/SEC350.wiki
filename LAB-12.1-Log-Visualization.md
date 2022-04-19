### Overview
------
For this lab we were tasked with creating creating a new stream, index set, and extractor to learn how to display logs in a more human readable way as well as getting accustomed to making these streams and setting rules for them. This tech journal article will cover how to create a stream, index set, and extractor. 

### Index Set Creation
-------
To create a new Index set, within Graylog, navigate to 'System/Indices'. You should see a page similar to the one below:   

![image](https://user-images.githubusercontent.com/78443183/164044356-92a4d2aa-4b8c-417b-a480-22bd8a4efd10.png)

From there, select 'Create index set' and you will be met with a page where you must enter the Title, Description, and Index prefix of this new index set. There is the option to change all of the preset options, however for the purpose of this lab I didn't change any of them. Once you are done the configuration, select 'save' at the bottom of the page and the index will be created. 

### Stream Creation
------
To create a stream, first select 'Streams' which is located at the top of the Graylog interface. When there you will be presented with a screen similar to the one below:  
  
![image](https://user-images.githubusercontent.com/78443183/164050191-92d31e30-493a-4ca4-90c7-ff03c23a24c3.png)

From there, select 'Create Stream' in the top right corner. When selected you will be presented with a window similar to the one below:

![image](https://user-images.githubusercontent.com/78443183/164050450-5423ba68-78ed-4109-bdbe-defd1dbe4fc9.png)

Next you will want to fill out the title and description of this new stream, as well as selecting the index set for this stream to use. When finished the configuration, hit save and the new stream will be created. For the stream to start functioning, you will need to select 'Start Stream' within the original stream menu. 

### Extractor Configuration
------
For this lab we were tasked with creating an extractor to extract SSH invalid and valid logins. To start navigate to 'System/Inputs' when at that page, you will be presented with all of the configurated inputs. On the input you would like to create this extractor on select 'Manage Extractors'. When done, you will be presented with a screen that looks similar to this:

![image](https://user-images.githubusercontent.com/78443183/164052092-74fc57b3-5495-4801-aa76-3a8d6942b49a.png)

From there select 'Get Started' under the 'Add extractor' section. You will be presented with a screen that should like the same as the one below:

![image](https://user-images.githubusercontent.com/78443183/164052402-0b2263be-e766-44f6-83a6-907b6b91d803.png)

There are two options here, you could either create this extractor based off of a recent message by selecting 'Load Message' or you could choose a specific message to use by selecting 'Message ID' and then entering the message id and the index of the message you wish. For the purposes of this lab I just loaded a recent message. Once a message is loaded you should be met with a screen that is very similar to the one below:

![image](https://user-images.githubusercontent.com/78443183/164053216-c005780a-2fd6-4c00-b6a4-7bfb439cb1e4.png)

From here, you will have to select the source field and the extractor type. For this purposes of this lab I will be showing how to configure a Grok Pattern extractor. With that in mind I will be selecting 'message' as the source field and 'Grok pattern' as the extractor type. You should then be met with a screen similar to the one below:

![image](https://user-images.githubusercontent.com/78443183/164053722-f2ca6878-ac85-4797-be40-e42c849d7b18.png)

From here you will have to enter the Grok pattern in the 'Pattern' field. Below are the grok patterns for the SSH invalid and valid logins.

##### SSH INVALID USER
-------
         invalid user\s*%{USERNAME:sshd_invalid_user}? from %{IP:sshd_client_ip}

##### SSH VALID USER

         (?<sshd_result>Accepted) %{WORD:sshd_auth_type} for %{USERNAME:sshd_user} from %{IP:sshd_client_ip} port %{NUMBER:sshd_port} %{WORD:sshd_protocol}


Next for the condition select 'Only attempt extraction if field contains string' and give the extractor a title. When finished select 'Create extractor' and the extractor will be created. 





