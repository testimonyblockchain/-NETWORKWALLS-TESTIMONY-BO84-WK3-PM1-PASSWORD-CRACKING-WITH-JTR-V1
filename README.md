# -NETWORKWALLS-TESTIMONY-BO84-WK3-PM1-PASSWORD-CRACKING-WITH-JTR-V1
my 3rd week of cybersecurity internship with networkwalks
# my 3rd week of cybersecurity internship with networkwalks
# first install johnny gui or john the ripper on ur pc
# task:Crack the password of attached PDF file (My Locked PDF1.pdf) using JTR JOHN and JTR JOHNNY tools on your Windows PC.
 i faced some erors while installing johnny gui,but i solved it
 # if u are using kali,u have to go to their web johny gui web and in the official ,copy the code and paste in ur terminal
 
 
 <img width="1366" height="768" alt="Screenshot From 2026-12-01 15-43-53" src="https://github.com/user-attachments/assets/19bd2961-06d5-490b-9342-603245565062" />

<img width="1366" height="768" alt="Screenshot From 2026-12-01 15-45-59" src="https://github.com/user-attachments/assets/7d7018b1-8f0e-417b-a7ee-da43886a72fc" />

<img width="1366" height="768" alt="Screenshot From 2026-12-01 15-46-29" src="https://github.com/user-attachments/assets/cb40214e-7244-4b29-82fd-764dbf3dbdae" />

 then we went to settings then browse here in the johnny gui
 
 <img width="1366" height="768" alt="Screenshot From 2026-12-01 15-44-59" src="https://github.com/user-attachments/assets/abbcf99a-96d8-4719-b5b2-388b8269feb1" />

 
# then i tried creating a locked pdf file to upload inside the onlinehashcrack.com,i had to install pyhanko sincwe i am using kali,it was  a little bit difficult,so i had to do pip install pyhanko in the terminal first ,CHANGE TO SOURCE VENV/BIN/ACTIVATE FIRST

<img width="1366" height="768" alt="Screenshot From 2026-12-03 10-56-06" src="https://github.com/user-attachments/assets/74d1d699-ca61-4609-a971-09814ebc1e6c" />


# then after that i wrote this command below in the terminaL
 echo "Test document for cracking practice" > test.txt

cd ~ && libreoffice --headless --convert-to pdf test.txt

<img width="1366" height="768" alt="Screenshot From 2026-12-03 11-15-44" src="https://github.com/user-attachments/assets/319e8015-5c91-48f5-850b-24eeb4f12836" />

convert /home/testimonyuji/test.txt as a Writer document -> /home/testimonyuji/test.pdf using filter : writer_pdf_Export

<img width="1366" height="768" alt="Screenshot From 2026-12-03 11-15-44" src="https://github.com/user-attachments/assets/2f70ce73-3897-4571-b9bf-aa659aa53caf" />

# then i copy the hash value of the file after uploading it on onlinehashcrack.com

<img width="1366" height="768" alt="Screenshot From 2026-12-03 11-01-59" src="https://github.com/user-attachments/assets/bda35429-7f90-4bae-9378-0f504003d3f5" />

then in johnny click open password files,then select ur file that has the hash value,create a password.txt file first,taht would have the hash value
<img width="1366" height="768" alt="Screenshot From 2026-12-03 11-03-31" src="https://github.com/user-attachments/assets/10845c4a-adff-43bb-b675-922692e65895" />

# now open the file 

<img width="1366" height="768" alt="Screenshot From 2026-12-03 11-03-45" src="https://github.com/user-attachments/assets/7341b9e5-8aea-4c52-8d09-5e6a5aff6d85" />
start a new attack on the file

<img width="1366" height="768" alt="Screenshot From 2026-12-03 11-04-19" src="https://github.com/user-attachments/assets/36882bc2-9013-4a97-b296-792302836359" />

# now open the file with the password u cracked

<img width="1366" height="768" alt="Screenshot From 2026-12-03 11-12-08" src="https://github.com/user-attachments/assets/18fa371a-9f34-4d82-bdbf-4804920ccceb" />

<img width="1366" height="768" alt="Screenshot From 2026-12-03 11-38-38" src="https://github.com/user-attachments/assets/d874869e-27e1-4965-bd06-1e41d98d8a67" />







then in johnny click open password files,then select ur file that has the hash value
