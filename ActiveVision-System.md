
# Pre-train and run with active vision
# =======================

# generate data
sudo deployment/run-docker.sh ~/agief-remote-run/WM_Hackathon/ ~/agief-remote-run/cerenaut-pt-core/ true python generate.py m2s-v0 configs/m2s_av_env.json 5000 ./data/gen_m2s


# pre-train fovea

sudo deployment/run-docker.sh ~/agief-remote-run/WM_Hackathon/ ~/agief-remote-run/cerenaut-pt-core/ true python pretrain_visual_cortex.py --config ./configs/pretrain_fovea.json --env m2s-v0 --env-config ./configs/m2s_av_env.json --env-data-dir=./data/gen_m2s --env-obs-key=fovea --model-file=./data/pretrain_m2s/fovea.pt --epochs 7


# pre-train peripheral

sudo deployment/run-docker.sh ~/agief-remote-run/WM_Hackathon/ ~/agief-remote-run/cerenaut-pt-core/ true python pretrain_visual_cortex.py --config ./configs/pretrain_full.json --env m2s-v0 --env-config ./configs/m2s_av_env.json --env-data-dir=./data/gen_m2s --env-obs-key=peripheral --model-file=./data/pretrain_m2s/peripheral.pt --epochs 7


# pre-train full

sudo deployment/run-docker.sh ~/agief-remote-run/WM_Hackathon/ ~/agief-remote-run/cerenaut-pt-core/ true python train_stub_agent.py m2s-v0 configs/m2s_av_env.json configs/stub_model_av.json configs/stub_agent_full.json



# run move_to_light game
sudo deployment/run-docker.sh ~/agief-remote-run/WM_Hackathon/ ~/agief-remote-run/cerenaut-pt-core/ true python train_stub_agent.py m2l-v0 configs/m2l_av_env.json configs/stub_model_av.json configs/stub_agent_full.json



# human play the active vision game
python keyboard_agent.py m2l-v0 configs/m2l_av_env.json

