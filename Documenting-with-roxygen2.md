# S4 classes

Objective: avoid 'R CMD check' error "Undocumented S4 classes".

Part 1: declaration of the class.
    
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

Part 2: constructor of the class.

    #' Constructor method of Sensor Class.
    #'
    #' @name Sensor
    #' @rdname Sensor-class
    setMethod("initialize", "Sensor", function(.Object,
      type = "character", num = "numeric", ...)  
    { 
      if(missing(type)) type <- "polymeric"
      if(missing(num)) num <- 1  
          
      validObject(.Object)      
      return(.Object)
    })

Part 3: wrapper function (optional).


    #' Wrapper function Sensor.
    #'
    #' @name Sensor
    #' @rdname Sensor-class
    #' @export
    Sensor <- function(...) new("Sensor", ...) 

Resulted file "Sensor-class.Rd".

    \name{Sensor-class}
    \alias{Sensor}
    \alias{Sensor-class}
    \title{Class Sensor.}
    \usage{
      Sensor(...)
    }
    \description{
      Class \code{Sensor} defines a gas sensor device.
    
      Constructor method of Sensor Class.
    
      Wrapper function Sensor.
    }

