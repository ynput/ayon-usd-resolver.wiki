# What is a Usd Resolver?
In the simplest terms, a USD resolver is a "plugin" that hooks into [OpenUsd](https://openusd.org/release/index.html) to allow the [asset Resolution system](https://openusd.org/release/api/ar_page_front.html) to "find" files. 

## Why do we want to manipulate this System? 
The advantage of writing a custom asset resolver is that we can connect USD very closely with AYON and ensure that all the nice features you can use with Ayon will improve when using USD. 
- here's an example. 
    - Let's say you have some published USD files on your AYON server. But you must mount the Network drive in different places on your workstations. Usually, this could get really annoying because you 
       - A. need every file with a relative path
      - B. you need to move the drive location. 
      - But if you use an asset Resolver communicating with AYON, the server can inform your USD instance about where to find the right files. Therefore, all file paths are absolute and always tracked by AYON. There is no risk of losing files on the go. 
### If everything is handled by Ayon, How do I Work with my 600+ node Render farm? 
   - Render farms are a very common problem when discussing asset resolution and server communication. 
        - Reasons for that are usually that many machines will ask the server for the same information and thereby practilcy DOOSing the system 
   - But because we write our own asset resolver, we can use a simple trick to eliminate that problem. we simply store a file that holds a frozen resolution state, later on the farm we load this file and disconnect the Ayon-Cpp-Api and thereby eliminating the option to communicate with the server while still storing the Resolution information. 
