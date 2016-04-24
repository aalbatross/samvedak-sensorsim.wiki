# Welcome to the samvedak-sensorsim wiki!

_**Introduction**_

Many times we come across a condition where we develop applications for sensors but it is hard to test it with varied configuration since the sensors are hardwares and configuring and testing them with application is cumbersome. samvedak-sensorsim is an approach to solve the problem generically. It is a general purpose sensor simulation library which help you generating sensor data according to the desired configuration quickly, it can be used for rapid prototyping and easy sensor based testing.

_**Features**_

1. Sensor/Device abstraction.

2. Allow setting frequency of data sampling.

3. Easy developing Sensor and Devices.

4. Supports asynchronous data receivers.

5. Supporting JSON format for values. Can accommodate any type of Values.

6. Facilitate users to specify the distribution of generated data explicitly.

7. Ease of usage.

_**Usage**_

1. Using Sensor

a. Synchronous Data Receiving:

    GenericSensor sensor = new GenericSensor(1000, “GEN_SENSOR",new SimulationDataDistribution(new BinomialDistribution(1000, .70)));
    sensor.start();
    System.out.println(sensor.getQuantity().getValue());

Creates a generic sensor which generates data every 1 second using BinomialDistribution. sensor.start(), starts the sensor. Current data from sensor can be received using sensor.getQuantity() function.

b. Asynchronous Data Receiving: 

    GenericSensor sensor = new GenericSensor(1000, “GEN_SENSOR",new SimulationDataDistribution(new BinomialDistribution(1000, .70)));
    sensor.addQuantityListener(new QuantityListener(){
	public void getQuantityChangeValues(QuantityChangeEvent evt) {
		System.out.println(evt.getValue().getJsonString());		
			}
		});
    sensor.start();

Adding a QuantityListener to the sensor helps receiving data asynchronously when it is changed.

2. Using Device

a. Synchronous Data Receiving:

         //Instantiate GenricSensor 1
         GenericSensor sensor1 = new GenericSensor(500, "GENERICSENSORTEST1",
                new SimulationDataDistribution(new BinomialDistribution(1000, .40)));
        //Instantiate GenericSensor 2
        GenericSensor sensor2 = new GenericSensor(500, "GENERICSENSORTEST2",
                new SimulationDataDistribution(new BinomialDistribution(1000, .30)));
        //Generic Device instantiation
        Vector<AbstractMeasurer> values= new Vector<AbstractMeasurer>();
        values.add(sensor2);
        values.add(sensor1);
        //Instantiating a GenericDevice with all sensors
        GenericDevice device = new GenericDevice(1000, "GENERICDEVICETEST",values);
        //starting the device
        device.start();
       // reading the values from device synchronously
       System.out.println(device.getQuantity().getValue());

b. Asynchronous Data Receiving:

    device.addQuantityListener(new QuantityListener(){
	public void getQuantityChangeValues(QuantityChangeEvent evt) {
		System.out.println(evt.getValue().getJsonString());		
			}
		});
    device.start();

3. Defining Custom Sensor and Device

Sensor is the device which measure/generate one parameter. Device measures multiple parameters. Device can have many devices and sensors.

a. Creating a CustomSensor:

Example for creating Ambient Humidity Sensor

    public class AmbientHumiditySensor extends Sensor{

    private static final String PRODUCT = "albatross";
    private static final String NAME = "Ambient_Humidity_Sensor";
    private static final String MEASURED_UNIT = "%";
 
    public AmbientHumiditySensor(long samplingFrequency, String friendlyName) {
        super(samplingFrequency, friendlyName, new SimulationDataDistribution( new BinomialDistribution(100,.8))      );
    }
    
    public AmbientHumiditySensor(long samplingFrequency, String friendlyName, SimulationDataDistribution distribution) {
        super(samplingFrequency, friendlyName, distribution);
    }

    public Type getType() {
        return new Type(Type.IsMeasuredAs.SENSOR, Category.SENSOR_HUMIDITY, PRODUCT, NAME, MEASURED_UNIT,this.getFriendlyName());
    }
    }

b. Creating a CustomDevice

Example for creating Accelerometer

    public class Accelerometer extends Device {

    private static final String PRODUCT = "albatross";
    private static final String NAME = "Accelerometer";
    private static final String MEASURED_UNIT = "m/s^2";

    public Accelerometer(long samplingFrequency, String friendlyName) {
        super(samplingFrequency, friendlyName,new Vector<AbstractMeasurer>());
        //Generic sensor creation sensor 1
        AccelerometerAXISSensor sensor1 = new AccelerometerAXISSensor(4000, "X");
        //Generic sensor creation sensor 2
        AccelerometerAXISSensor sensor2 = new AccelerometerAXISSensor(4000, "Y");
        //Generic sensor creation sensor 3
        AccelerometerAXISSensor sensor3 = new AccelerometerAXISSensor(4000, "Z");
        
        this.addSensorOrDevice(sensor1);
        this.addSensorOrDevice(sensor2);
        this.addSensorOrDevice(sensor3);
        this.ensureAllSensorsAreStart();
    }

    public Accelerometer(long samplingFrequency, String friendlyName,Vector<AbstractMeasurer> listOfSensors) {
        super(samplingFrequency, friendlyName,listOfSensors);
    }

    public Type getType() {
    return new Type(Type.IsMeasuredAs.DEVICE, Category.DEVICE_ACCELEROMETER, PRODUCT, NAME, MEASURED_UNIT,this.getFriendlyName());
    }
    }


Example: Creating Simulated SmartPhone with Accelerometer,Humidity and Ambient Temperature sensors using samvedak-sensorsim.


    public class SmartPhone extends Device {

    private static final String PRODUCT = "albatross";
    private static final String NAME = "SmartPhone";
    private static final String MEASURED_UNIT = "no units";

    public SmartPhone(long samplingFrequency, String friendlyName) {
        super(samplingFrequency, friendlyName,new Vector<AbstractMeasurer>());
        //Generic sensor creation sensor 1
        Accelerometer sensor1 = new Accelerometer(4000, "Accelerometer");
        //Generic sensor creation sensor 2
        AmbientHumiditySensor sensor2 = new AmbientHumiditySensor(4000, "Humidity");
        //Generic sensor creation sensor 3
        AmbientTemperatureSensor sensor3 = new AmbientTemperatureSensor(4000, "Temperature");
        
        this.addSensorOrDevice(sensor1);
        this.addSensorOrDevice(sensor2);
        this.addSensorOrDevice(sensor3);
        this.ensureAllSensorsAreStart();
    }

    public SmartPhone(long samplingFrequency, String friendlyName,Vector<AbstractMeasurer> listOfSensors) {
        super(samplingFrequency, friendlyName,listOfSensors);
    }

    public Type getType() {
        return new Type(Type.IsMeasuredAs.DEVICE, Category.DEVICE_SMARTPHONE, PRODUCT, NAME, MEASURED_UNIT,this.getFriendlyName());
    }
    }

3. Analysing Output of Sensor and Device

a. Output of one sensor

    {
	//Defining type of Sensor
	"type": {
		"type": "SENSOR",
		"ofCategory": "Simulator.GenericSensor",
		"productOf": "albatross",
		"name": "albatross.genericsensor",
		"measurementUnits": "albatross.virtualunits",
		"friendlyName": "GENERICSENSORTEST"
	},
	//Value obtained from Sensor
	"value": 719,
	//Value generated at time in ms
	"timeOfOccurence": 1461497717244,
	//UniqueID for sensor
	"sourceID": “375a7485-73b2-49d5-bd3f-a35d690c09c6",
	//measurement of sensor
	"unitOfMeasurement": "albatross.virtualunits"
    }

b. Output of SmartPhoneDevice

    {
	//Defining type of Device
	"type": {
		"type": "DEVICE",
		"ofCategory": "Simulator.Device.SmartPhone",
		"productOf": "albatross",
		"name": "SmartPhone",
		"measurementUnits": "no units",
		"friendlyName": "SmartPhone1"
	},
	//Device and Sensors Specified Reading
	"value": [{
		"type": {
			"type": "DEVICE",
			"ofCategory": "Simulator.Device.Accelerometer",
			"productOf": "albatross",
			"name": "Accelerometer",
			"measurementUnits": "m/s^2",
			"friendlyName": "Accelerometer"
		},
		"value": [{
			"type": {
				"type": "SENSOR",
				"ofCategory": "Simulator.AmbientHumidity",
				"productOf": "albatross",
				"name": "Accelerometer_AXIS",
				"measurementUnits": "m/s^2",
				"friendlyName": "X"
			},
			"value": 0.6992723493560127,
			"timeOfOccurence": 1461497894341,
			"sourceID": "993af1dc-7443-4f9b-99de-b0be416bb5a2",
			"unitOfMeasurement": "m/s^2"
		}, {
			"type": {
				"type": "SENSOR",
				"ofCategory": "Simulator.AmbientHumidity",
				"productOf": "albatross",
				"name": "Accelerometer_AXIS",
				"measurementUnits": "m/s^2",
				"friendlyName": "Y"
			},
			"value": 0.707546559676673,
			"timeOfOccurence": 1461497894341,
			"sourceID": "54621f0d-02cb-4c68-b5a6-761464ffc476",
			"unitOfMeasurement": "m/s^2"
		}, {
			"type": {
				"type": "SENSOR",
				"ofCategory": "Simulator.AmbientHumidity",
				"productOf": "albatross",
				"name": "Accelerometer_AXIS",
				"measurementUnits": "m/s^2",
				"friendlyName": "Z"
			},
			"value": 0.8815001038320297,
			"timeOfOccurence": 1461497894341,
			"sourceID": "f9b1269f-346a-4957-8bb4-e2740428a50f",
			"unitOfMeasurement": "m/s^2"
		}],
		"timeOfOccurence": 1461497898346,
		"sourceID": "31d7b6f8-4cf4-432e-aec5-633db9c326d1",
		"unitOfMeasurement": "m/s^2"
	}, {
		"type": {
			"type": "SENSOR",
			"ofCategory": "Simulator.AmbientHumidity",
			"productOf": "albatross",
			"name": "Ambient_Humidity_Sensor",
			"measurementUnits": "%",
			"friendlyName": "Humidity"
		},
		"value": 75,
		"timeOfOccurence": 1461497898351,
		"sourceID": "71b5805d-a772-40d9-bcb7-b3a08702505d",
		"unitOfMeasurement": "%"
	}, {
		"type": {
			"type": "SENSOR",
			"ofCategory": "Simulator.AmbientTemperature",
			"productOf": "albatross",
			"name": "Ambient_Temperature_Sensor",
			"measurementUnits": "degreeCelsius",
			"friendlyName": "Temperature"
		},
		"value": 36,
		"timeOfOccurence": 1461497898350,
		"sourceID": "2c12adcf-dbbf-4102-9275-a36c292df154",
		"unitOfMeasurement": "degreeCelsius"
	}],
	//time in ms when the data was gathered by device
	"timeOfOccurence": 1461497898415,
	//Unique ID of Device
	"sourceID": “1dfd0722-ed3b-4ad9-b6de-c748685ccbc9",
	//Device units , it cannot have any unit the value is a composition of many sensors/Device.
	"unitOfMeasurement": "no units"
    }

	
4. Sampling Data using Statistical Distributions and its usage

a. IntegerDistribution : The statistical distribution which generates values as Integer. 

Example: BinomialDistribution,GeometricDistribution.PoissonDistribution
	BinomialDistribution:
      
    GenericSensor sensor = new GenericSensor(1000, “GEN_SENSOR",new SimulationDataDistribution(new BinomialDistribution(1000, .70)));
	
b. RealDistribution: The statistical distribution which generates values as RealNumbers. 
Example: NormalDistribution, Laplace Distribution. Cauchy Distribution
	NormalDistribution:
    
    GenericSensor sensor = new GenericSensor(1000, “GEN_SENSOR",new SimulationDataDistribution(new NormalDistribution(50, 20)));

c. GenericObjectDistribution : The custom distribution can generate any objects (Character,String,Audio,Video,Files) provided in the dictionary based on the results of IntegerDistribution provided. Result of IntegerDistribution should always be less than equal to Dictionary size.


    Vector dictionary= new Vector();
        dictionary.add("Ravi");
        dictionary.add("Kavi");
        dictionary.add("Pavi");
        GenericSensor sensor1 = new GenericSensor(4000, "GENERICObjectSENSORTEST1",
                new SimulationDataDistribution(new GenericObjectDistribution(new BinomialDistribution(3, .40),dictionary)));


d. RecordedSequenceDistribution : Sometime we need to repeat same values again and again. Example simulating a condition when temperature increases every 5 min 1 degree. Insert all the data in dictionary with increment of 1 in sequence, set sampling to be 60000(1min). This custom distribution generates dictionary values in sequence. After completion of the dictionary it replay from first like a record plays again.

    Vector dictionary= new Vector();
        dictionary.add("Ravi");
        dictionary.add("Kavi");
        dictionary.add("Pavi");
		GenericSensor sensor = new GenericSensor(2000, "GENERICSENSORTEST",
				new SimulationDataDistribution(new RecordedSequenceDistribution(dictionary)));

_* Installation *_

The project is a maven project. 

https://github.com/aalbatross/samvedak-sensorsim.git

mvn clean install

coordinates for sensorsim-core

    <dependency>
        <groupId>com.albatross.sensor.sim</groupId>
        <artifactId>sensorsim-core</artifactId>
        <version>0.0.1-SNAPSHOT</version>
    </dependency>

coordinates for sensorsim-measurable

    <dependency>
        <groupId>com.albatross.sensor.sim</groupId>
        <artifactId>sensorsim-measurables</artifactId>
        <version>1.0-SNAPSHOT</version>
    </dependency>

