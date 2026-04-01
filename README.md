# iofsstat

## check the specific disk(replace sda to your specific disk name)
sudo nohup python3 ./iofsstat.py -d sda -c 2 > iofsstat.log 

## check all disk 
sudo nohup python3 ./iofsstat.py -t 20 -m -f -c 2 > iofsstat.log 
