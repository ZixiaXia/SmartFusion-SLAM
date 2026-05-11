# SmartFusion-SLAM                                             

  [![Dataset on HF](https://img.shields.io/badge/%F0%9F%A4%97%20Dataset-CaScenes-yellow)](https://huggingface.co/datasets/Zixia3/CaScenes)     
  [![License: CC BY 
  4.0](https://img.shields.io/badge/Dataset%20License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)              
                                                                 
  This repository hosts the dataset and accompanying code for the paper:                                                                       
                                                                 
  **SmartFusion-SLAM: From Passive Fusion to Temporal Uncertainty-Aware Sensor Adaptation in BEV SLAM**                                        
  
  ---                                                                                                                                          
                                                                 
  ## 📦 Dataset: CaScenes

  **CaScenes** is a multi-sensor dataset for BEV segmentation and BEV SLAM, collected in the [CARLA](https://carla.org/) simulator.            
  
  - 🤗 **Hugging Face**: <https://huggingface.co/datasets/Zixia3/CaScenes>                                                                     
  - 📊 **48,453 keyframes** across **96 segments** in 3 weather conditions (Sunny, Night, Rainy) in Town01
  - 🚗 6 surround-view cameras + 1 top LiDAR + 5 radars + GNSS + IMU + BEV map ground truth                                                    
  - 📐 Full ego pose (`ego2global`) and sensor-to-ego calibration matrices
                                                                                                                                               
  | Split | Scenarios | Segments | Frames |                      
  |---|---|---|---|                                                                                                                            
  | train | Town01_{Sunny, Night, Rainy} (50 vehicles each) | 66 | 38,768 |
  | test  | Town01_{Sunny, Night, Rainy} (50 vehicles each) | 30 |  9,685 |                                                                    
                                                                                                                                               
  ### Download                                                                                                                                 
                                                                                                                                               
  \`\`\`bash                                                     
  pip install -U huggingface_hub
  hf download Zixia3/CaScenes --repo-type=dataset --local-dir ./CaScenes_release
  \`\`\`                                                                                                                                       
  
  Then follow the [extract instructions](https://huggingface.co/datasets/Zixia3/CaScenes#download--extract) on the dataset page, or use the    
  bundled `download.py`:                                         
                                                                                                                                               
  \`\`\`bash                                                     
  python download.py --out ./workspace
  \`\`\`

  ### License                                                                                                                                  
  
  The dataset is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to use and adapt with attribution.            
                                                                 
  ---

  ## 📄 Citation                                                                                                                               
  
  Coming soon.
                                                                                                                                               
  Please also credit [CARLA](https://carla.org/):                

  > Dosovitskiy et al. *CARLA: An Open Urban Driving Simulator.* CoRL 2017.  
