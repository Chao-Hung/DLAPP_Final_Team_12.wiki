Welcome to the DLAPP_Final_Team_12 wiki!

This code is made by yolo V3.

Because the Model file is too big to upload on GitHub, please get the Model file in below google drive page if you need:


After getting the code (from this git) and model, you could direct put your files (videos or images are allowed) in a folder,
then execute command below:

`python detect.py --cfg cfg\yolov3_ori_final.cfg --source [your_vedio_or_image] --names data\final.names --weights [model_get_from_google_drive]`

An Example shows below:

`python detect.py --cfg cfg\yolov3_ori_final.cfg --source original_video_final --names data\final.names --weights final_model\best.pt`

For the example in the download file, it will tag object with Recyclable / Non-Recyclable / Valuables.
Original Video:



Tagged Video:



Disclaimer: This page is only for Final Project in College, if there exists any problem, please let me know, thank you!