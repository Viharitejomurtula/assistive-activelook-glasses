# Phone Camera  --> Captures Frames
    ↓
# Sample Frames --> Passes Frames to Hazard Processor
    ↓

# Process Frames
    ↓
# Crop Floor                 -->     Outputs Risk State
    ↓
# Detect Edges
    ↓


# Risk Scoring                              
                        struct RiskState {
                            riskLevel: SAFE | CAUTION | STOP
                            direction: LEFT | CENTER | RIGHT | NONE
                            score: Float
                        }
    ↓
# Direction Deciding  --> Whichever direction's risk is highest is outputted
    ↓
# Alert Decision Engine  --> Determines when to trigger an alert
    ↓
# Active Look Display  --> Actual Display on Glasses dashboard