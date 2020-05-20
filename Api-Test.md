### 1.Action Model
> http://localhost:8080/api/action_model
```
# Send:
{
    "file": `Your music`
}
# Receive:
{
    "data": {
        "id": 1,
        "basic_action": "\n(:durative-action abandon\n    :parameters (?rate - rate)\n ...",
        "dummy_action": "(:durative-action dummyAction\n ...},
    "status": 1
}
```
### 2.Music Analysis
> http://localhost:8080/api/music_analysis
```
# Send:
{
    "request_id":1,
    "config":{"accurate": "0.1", "cluster-count": "5", "cluster-method": "k-mean", "slow-rate": "1.15", "mid-rate": "1", "fast-rate": "0.85", "type-weight": "5", "action-select": "6", "planner": "optic", "mt": "4", "st": "0.4", "segment_type": "cluster", "best_rate": "yes", "dummy_action": "no", "dummy_proportion": "0.1", "segment": "many", "plan_function": "parallel", "classifier": "no", "beat_tracker": "no", "action_coherent": "no", "time_restrict": "20", "action_frequency": "yes", "dance_type": "pop"}
	
}

# Receive:
{
    "data": {
        "segment_result": [
            [
                0.0,
                11.514285714285712,
                1
            ],
            [
                11.514285714285712,
                15.352380952380951,
                3
            ],
            [
                15.352380952380951,
                34.542857142857144,
                2
            ],
           ...
        ]
    },
    "status": 1
}
```
### 3.Planning Generation
> http://127.0.0.1:8080/api/planning_generation
```
# Send:
{
    "request_id":1,
    "config":{"accurate": "0.1", "cluster-count": "5", "cluster-method": "k-mean", "slow-rate": "1.15", "mid-rate": "1", "fast-rate": "0.85", "type-weight": "5", "action-select": "6", "planner": "optic", "mt": "4", "st": "0.4", "segment_type": "cluster", "best_rate": "yes", "dummy_action": "no", "dummy_proportion": "0.1", "segment": "many", "plan_function": "parallel", "classifier": "no", "beat_tracker": "no", "action_coherent": "no", "time_restrict": "20", "action_frequency": "yes", "dance_type": "pop"}
	
}
# Receive:
 "data": {
        "plan_list": {
            "0": {
                "seq": 0,
                "domain":...,
                "problem":...,
                "plan": [
                    "; Time 1.29\n",
                    "0.000: (swinghandsfootside slow)  [2.156]\n",
                    "2.157: (scratchinghead slow)  [2.066]\n",
                    "4.224: (enlargebosmhoodwink)  [0.906]\n",
                    "5.131: (scratchinghead slow)  [2.066]\n",
                    "7.198: (rotatingrighthand)  [1.781]\n",
                    "8.980: (backwardtocentre)  [0.500]\n",
                    "9.481: (righthook slow)  [1.284]\n",
                    "10.766: (crossfingers)  [0.781]\n"
                ]
                }
       }
    },
    "status": 1
}
```
### 4.Script Generation
> http://127.0.0.1:8080/api/script_generation
```
# Send:
{
    "request_id":1
}
# Receive:
{
    "data": {
        "script": "<?xml version=\"1.0\" encoding=\"utf-8\" standalone=\"yes\"?>\n<Root name=\"R+Motion\" ...},
    "status": 1
}
```