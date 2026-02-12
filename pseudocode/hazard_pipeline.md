# Constants:
- FLOOR_CROP_PERCENT = 40     --> Analysis is only performed on bottom 40 percent of frame(floor)

- CANNY_LOW_THRESHOLD = 80      --> Lower end threshold ensures noise isn't picked up like carpet texture and lighting flickers
- CANNY_HIGH_THRESHOLD = 160    --> Higher end threshold ensures small objects and soft-edged hazards aren't missed
  
- SAFE_THRESHOLD = 0.015      --> edge density = (# edge pixels) / (total pixels in crop), if too low --> not sensetive enough, if too high --> too sensetive
- CAUTION_THRESHOLD = 0.030   --> 3% of pixels are edges in a significant way, if too low --> everything detected as a hazard, if too high --> only very large objects will be detected
- ALERT_COOLDOWN_SECONDS = 1.0 --> Prevents display from being spammed
- DISPLAY_DURATION_MILLI_SECONDS = 300 -->Short enough to not be distracted, long enough to be noticed


# Frame Processing Loop:
onNewFrame(frame):

    cropped = cropBottomPercent(frame, FLOOR_CROP_PERCENT)  --> CROPS FRAME SO ONLY FLOOR IS PROCESSED

    gray = convertToGrayscale(cropped) --> CONVERTS TO GRAYSCALE FOR HIGHER CONTRAST ON EDGES FOR EASIER DETECTION

    blurred = gaussianBlur(gray) --> BLURS IMAGE TO GET RID OF NOSIE

    edges = cannyEdgeDetect(blurred, 
                            CANNY_LOW_THRESHOLD,
                            CANNY_HIGH_THRESHOLD)  --> EDGES ARE WHITE LINES WHILE BACKGROUND IS BLACK, HIGH CONTRAST 

    edgeDensity = countEdgePixels(edges) / totalPixels(edges) --> CALCULATES PERCENTAGE OF TOTAL PIXELS WHICH ARE EDGES

    newEdges = edges AND (NOT previousEdges) --> ONLY KEEPS EDGES THAT WEREN'T IN THE LAST FRAME, NEW OBJECTS WITHIN FIELD OF VIEW

    newEdgeDensity = countEdgePixels(newEdges) / totalPixels(edges) --> HOW MUCH DID THE PIXEL PERCENTAGE CHANGE FROM THE LAST FRAME

    leftDensity, centerDensity, rightDensity =    --> SPLIT REGION INTO LEFT, CENTER, AND RIGHT
        computeRegionDensities(newEdges)

    direction = regionWithMaxDensity(leftDensity,     --> PICK DIRECTION WITH MOST EDGE PIXEL COMPOSITION
                                     centerDensity, 
                                     rightDensity)

    riskScore = (0.6 * newEdgeDensity) +                    --> RISK SCORE CALCULATED WEIGHTING NEWLY APPEARING EDGES MORE
                (0.4 * edgeDensity)   

    riskLevel = classifyRisk(riskScore)        --> TRANSFORM NUMBER INTO RISK CLASSIFICATION

    previousEdges = edges  --> SAVE FRAME FOR NEXT FRAME PROCESSING COMPARISON

    return RiskState(riskLevel, direction, riskScore)  --> PACKAGE INTO A SINGLE OBJECT AND RETURN IT

# Risk Classification Logic:

classify_risk(score):
    if score < SAFE_THRESHOLD:
        return SAFE
    if SAFE_THRESHOLD <= score < CAUTION_THRESHOLD:
        return CAUTION

    if score >= CAUTION_THRESHOLD:
        return STOP

# Alert Decision Logic:
shouldTriggerAlert(currentRisk, lastRisk, lastAlertTime):

    if currentRisk.level > lastRisk.level:
        return true

    if currentRisk.level >= CAUTION and
       (currentTime - lastAlertTime) > ALERT_COOLDOWN_SECONDS:
        return true

    return false

# Display Mapping:
if riskLevel == SAFE:
    clearDisplay()

if riskLevel == CAUTION:
    showIcon("dot", direction)

if riskLevel == STOP:
    showIcon("stop_bar", direction)

wait DISPLAY_DURATION_MS

clearDisplay()