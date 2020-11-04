The Active Vision system is implemented in the ActiveVisionEnv Environment, a base class for the games.
It is not used in the basic config of the m2s and dm2s games, but can be enabled.

A game called MoveToLight or m2l for short (env name = m2l_v0), is available to show the Active Vision system in operation.

Example commands to play the game manually and with an agent are shown below (using Docker - see Deployment page).
The paths are specific to our machines, so you'll need to modify those when running.


## Human gameplay of the active vision game
`python keyboard_agent.py m2l-v0 configs/m2l_av_env.json`


## Pre-train (on m2s) and run m2l with Active Vision

### Generate data
`sudo deployment/run-docker.sh ~/agief-remote-run/WM_Hackathon/ ~/agief-remote-run/cerenaut-pt-core/ true python generate.py m2s-v0 configs/m2s_av_env.json 2000 ./data/gen_m2s_av`


### Pre-train fovea
`sudo deployment/run-docker.sh ~/agief-remote-run/WM_Hackathon/ ~/agief-remote-run/cerenaut-pt-core/ true python pretrain_visual_cortex.py --config ./configs/pretrain_fovea.json --env m2s-v0 --env-config ./configs/m2s_av_env.json --env-data-dir=./data/gen_m2s_av --env-obs-key=fovea --model-file=./data/pretrain_m2s_av/fovea.pt --epochs 7`


### Pre-train peripheral
`sudo deployment/run-docker.sh ~/agief-remote-run/WM_Hackathon/ ~/agief-remote-run/cerenaut-pt-core/ true python pretrain_visual_cortex.py --config ./configs/pretrain_peripheral.json --env m2s-v0 --env-config ./configs/m2s_av_env.json --env-data-dir=./data/gen_m2s_av --env-obs-key=peripheral --model-file=./data/pretrain_m2s_av/peripheral.pt --epochs 7`



### Run move_to_light game
`sudo deployment/run-docker.sh ~/agief-remote-run/WM_Hackathon/ ~/agief-remote-run/cerenaut-pt-core/ true python train_stub_agent.py m2l-v0 configs/m2l_av_env.json configs/stub_model_av.json configs/stub_agent_av.json`
