docker run -it -v absolute_path_to_folder:/dataset unfmontreal/dcm2bids dcm2bids_scaffold -o dataset

docker run -it -v absolute_path_to_folder:/dataset unfmontreal/dcm2bids dcm2bids_helper -d /dataset/sourcedata/dcm_qa_nih/In/ -o /dataset/tmp_dcm2bids/helper 
