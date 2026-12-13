git clone ssh://git@xebec.cylabacademy.net:35406/git/challenge.git
Cloning into 'challenge'...
The authenticity of host '[xebec.cylabacademy.net]:35406 ([77.113.98.131]:35406)' can't be established.
ED25519 key fingerprint is: SHA256:1odBG5QS6s8zkw/oWmi0D5GNF7TlseIjzjR/3WUihM4
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:1: [hashed name]
    ~/.ssh/known_hosts:4: [hashed name]
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '[xebec.cylabacademy.net]:35406' (ED25519) to the list of known hosts.
git@xebec.cylabacademy.net's password: 
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
Receiving objects: 100% (3/3), done.

git config user.name "root"      
                                                                                                                    
┌──(kali㉿kali)-[~/challenge]
└─$ git config user.email "root@academy'               
dquote> 
                                                                                                                    
┌──(kali㉿kali)-[~/challenge]
└─$ git config user.email "root@academy"  
                                                                                                                    
┌──(kali㉿kali)-[~/challenge]
└─$ cat > flag.txt
hello
^C
                                                                                                                    
┌──(kali㉿kali)-[~/challenge]
└─$ git add flag.txt                    
                                                                                                                    
┌──(kali㉿kali)-[~/challenge]
└─$ git commit -m "hello"
[master bc1f1cb] hello
 1 file changed, 1 insertion(+)
 create mode 100644 flag.txt
                                                                                                                    
┌──(kali㉿kali)-[~/challenge]
└─$ git push             
git@xebec.cylabacademy.net's password: 
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 2 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 264 bytes | 264.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Author matched and flag.txt found in commit...
remote: Congratulations! You have successfully impersonated the root user
remote: Here's your flag: academy{1mp3rs0n4t4_g17_345y_848d6f9d}
To ssh://xebec.cylabacademy.net:35406/git/challenge.git
   35e4fb2..bc1f1cb  master -> master
