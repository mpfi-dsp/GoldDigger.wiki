### This page provides instructions on how to add a new trained model to the GoldDigger web tool. 

* Within the GoldDigger/scripts folder, locate and open download_models.sh. 
* At the top of the download_models.sh file, copy and paste one of the "mkdir" lines, and replace the end of the path with the name of the new trained model. For example, one could duplicate the line `mkdir -p media/PIX2PIX/checkpoints/greenonly_0422/` and then replace `greenonly_0422` with the name of the new model. 

![Screenshot of the beginning of download_models.sh (mkdir statements)](https://user-images.githubusercontent.com/61287427/116264182-16fb8b80-a748-11eb-8053-41abab973269.png)

* Upload the new trained model to Microsoft SharePoint or OneDrive, and copy the link to the file's location. Make sure that link access is set to "Anyone with the link can view."
* Duplicate one of the wget lines in the download_models.sh file, and replace the link with the link to the new model's location. 

![wget lines in download_models.sh](https://user-images.githubusercontent.com/61287427/116265310-0566b380-a749-11eb-9021-eff1c2909c37.png)

* Delete the part of the new link that is after the "?" and replace it with "download=1". 
For example, if the link is "https://maxplanckflorida.sharepoint.com/:u:/s/dsp-tm/EYAW60h1luRGmW-Qqu2lXCIBX2TAxxMuLrrowH2vpyMIuA?e=VfSQff", then delete "e=VfSQff" and replace it with "download=1" so that the new link is "https://maxplanckflorida.sharepoint.com/:u:/s/dsp-tm/EYAW60h1luRGmW-Qqu2lXCIBX2TAxxMuLrrowH2vpyMIuA?download=1".
* At the end of this line, replace the folder name in the file path with the name of the new trained model. For example, if the file path is "media/PIX2PIX/checkpoints/greenonly_0422/latest_net_G.pth", replace "greenonly_0422" with the name of the new model.
* Save download_models.sh.
* Within the command line in the GoldDigger folder, run `$ sh scripts/download_models.sh` to download the new trained model.
* Check media/PIX2PIX/checkpoints to ensure that the new trained models have been downloaded correctly.
* To make the new model appear in the dropdown on the GoldDigger webtool, open GoldDigger/GDapp/models.py. 
* At the beginning of the file, there should be a list called `TRAINED_MODEL_CHOICES`. Add an item to this list in the format `('model_folder_name', 'Webtool Display Name')`

![TRAINED_MODEL_CHOICES](https://user-images.githubusercontent.com/61287427/116267701-a73ad000-a74a-11eb-9fb8-8b12952bbcbe.png)

The `model_folder_name` needs to match the name of a folder inside media/PIX2PIX/checkpoints

* Save and close models.py and restart the webtool.




### Troubleshooting

* "ERROR 403: Forbidden" after running download_models.sh

![ERROR 403: Forbidden](https://user-images.githubusercontent.com/61287427/116267114-1bc13f00-a74a-11eb-983d-7ff7446542fb.png)

This means that the link to the new model does not have the correct permission settings. Within SharePoint/OneDrive, make sure the link is set to "Anyone with the link can view."