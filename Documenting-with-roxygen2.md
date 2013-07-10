# S4 classes

Objective: avoid 'R CMD check' error "Undocumented S4 classes".

Part 1: declaration of the class.

`
test
df
df
`

    
    #' Class Sensor.
    #'
    #' Class \code{Sensor} defines a gas sensor device.
    #'
    #' @name Sensor-class
    #' @rdname Sensor-class
    #' @exportClass Sensor
    setClass(Class = "Sensor", 
      representation = representation(
        type = "character", num = "numeric"),  
      validity = validSensor
    )

