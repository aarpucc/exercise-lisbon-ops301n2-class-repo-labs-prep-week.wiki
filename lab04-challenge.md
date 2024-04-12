└─$ cat challenge04.txt 
#!/bin/bash 

#Function to display menu with all possible options
mainmenu() {
        echo "MENU:"
        echo "1.Hello World"
        echo "2.Ping self"
        echo "3.IP info"
        echo "4.Exit" 
}


#Function to print “Hello world!” to the screen
helloworld() {  
        echo "Hello World!"

}


#Funciton to define Ping self (pings this computer’s loopback address)
#command ping [option] <DNS name or ips address>
#option -c <count>  stop after <count> replies

pingself() {  
        ping -c 3 127.0.0.1

}


#Function to show network information (print the network adapter information for this computer)
#command ip a  show ip information avaiable
ipinfo() {
       ip a

}       

#Function to run all the defined premisses

main() {
        while true; do 
                mainmenu

                read -p "Choose your option" choise
                case $choise in
                done

        }
