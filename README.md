
### Install ###

1. Download this repository

2. Build docker image

		nvidia-docker build -t cresi /path_to_cresi/docker/[cpu, gpu]
	
3. Create docker container (all commands should be run in this container)

		nvidia-docker run -it --rm -ti --ipc=host --name cresi_image cresi
	

____
### Prep ###

1. Prepare train/test data, e.g.:

		python /path_to_cresi/cresi/data_prep/speed_masks.py
	
2. Edit .json file to select desired variables and point to appropriate directories


____
### Train ###

1. All at once

		cd /path_to_cresi/cresi
	
		./train.sh configs/sn5_baseline.json


2. Run commands individually

	A. Generate folds (within docker image)

		python /path_to_cresi/cresi/00_gen_folds.py configs/sn5_baseline.json

	B. Run train script (within docker image)

		python /path_to_cresi/cresi/01_train.py configs/sn5_baseline.json --fold=0
	


____
### Test ###


1. All at once

		cd /path_to_cresi/cresi
	
		./test.sh configs/sn5_baseline.json
	

2. Run commands individually


	A. Execute inference (within docker image)

		python /path_to_cresi/cresi/02_eval.py configs/sn5_baseline.json

	B. Merge predictions (if required)

		python /path_to_cresi/cresi/03a_merge_preds.py configs/sn5_baseline.json
	
	C. Stitch together mask windows (if required)

		python /path_to_cresi/cresi/03b_stitch.py configs/sn5_baseline.json

	D. Extract mask skeletons

		python /path_to_cresi/cresi/04_skeletonize.py configs/sn5_baseline.json
	
	E. Create graph

		python /path_to_cresi/cresi/05_wkt_to_G.py configs/sn5_baseline.json

	F. Infer road travel time and speed limit

		python /path_to_cresi/cresi/06_infer_speed.py configs/sn5_baseline.json
	

Outputs will look something like the image below:

![Alt text](/results/images/vegas_speed.jpg?raw=true "Header")
