import paho.mqtt.client as mqtt
import time
import json

student_name = "BHONAGIRI LAXMI NARASIMHA"
unique_id = "42732009"
topic = "home/narsimha-2025/sensor"

broker = "192.168.1.9"
port = 1883

def on_connect(client, userdata, flags, rc):
    print("Connected with result code", rc)

client = mqtt.Client()
client.username_pw_set("narsimha", "narsimha@1210")
client.on_connect = on_connect

client.connect(broker, port, 60)
client.loop_start()

while True:
    data = {
        "student_name": student_name,
        "unique_id": unique_id,
        "temperature": 25,  
        "humidity": 60,      
        "gas": 120           
    }
    result = client.publish(topic, json.dumps(data))
    print("Published:", data)
    time.sleep(5)
