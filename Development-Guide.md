## How to develop REST API endpoints for OCPP commands

To implement a REST API endpoint for issuing an OCPP 1.6 or 2.0.1 command that is initiated by the CSMS (e.g., a Reset command), follow the steps bellow:

1. First, create the serializer of the REST API request in `api/serializers.py`. In this file, create a serializer for the endpoint, like the following:

    ```python
    class Ocpp16ResetSerializer(OcppCommandSerializer):
        reset_type = serializers.ChoiceField(choices=tuple(member.value for member in ocppv16_enums.ResetType))
    ```

    Some notes:
    - Note the class name. It starts with `Ocpp16` (or `Ocpp201`), then the OCPP commmand name follows, and it ends with `Serializer`.
    - It inherits the `OcppCommandSerializer`, which defines the parameters that must be accepted by all OCPP commands. In particular, all OCPP commands must accept the `chargepoint_id` and the `sync` parameter.
    - The new serializer extends the `OcppCommandSerializer` by defining only the extra parameters that are associated with the corresponding OCPP command.
    - In case a field is Enum, try to use the enums from the MobilityHouse ocpp library. Moreover, use the `required=False` and `default=None` arguments for optional fields according to the OCPP standard.

2. Next, define the API View inside `api/views.py` like the following:

    ```python
    from api.serializers import Ocpp16ResetSerializer

    class Ocpp16ResetApiView(OcppApiView):
        serializer_class = Ocpp16ResetSerializer
        tasks_function = ocpp16_reset_task
    ```

    Some notes:
    - Note the class name. It starts with `Ocpp16` (or `Ocpp201`), then the OCPP commmand name follows, and it ends with `ApiView`.
    - Specify the serializer previously created in `serializer_class`.
    - In `tasks_function`, specify the name of the celery task function you will create next. Note the function name. It always starts with `ocpp16_` or `ocpp201_`, then the OCPP command name follows, and it ends with `_task`. This function will call the respective API endpoint of `csms.py` to send the OCPP command to the respective EVCS.

3. Next, create a celery task function that calls the REST API endpoint of `csms.py` corresponding to your OCPP command (you will create this endpoint next). To do that, define a function inside `api/tasks.py` like this:

    ```python
    @shared_task()
    def ocpp16_reset_task(data):
        message = requests.post("http://" + csms_hostname + ":9000/ocpp16/reset/" + chargepoint_id, json=data).json()
        send_task_update(message)
        return message
    ```

    Some notes:
    - Each function starts with the `@shared_task()` decorator.
    - Note the function name. It always starts with `ocpp16_` or `ocpp201_`, then the OCPP command name follows, and it ends with `_task`.
    - All command parameters are passed by the ApiView in the `data` dictionary. 
    - At the end, the command respond is provided to the `send_task_update()`, which broadcasts the results via Django Channels.

    > Please note that after changing `tasks.py`, you need to restart the celery worker in order for the changes to take effect. It usually restarts automatically by saving the file.


4. Now we create the REST API endpoint to the Sanic server of the CSMS, which is utilised by Django to initiate actions towards the OCPP server and the ChargePoint objects). In particular, under the CSMS REST API comment section of the `csms.py` file, create a new function, like this:

    ```python
    # Reset (hard or soft)
    @app.route("/ocpp16/reset/<chargepoint_id:str>", methods=["POST"])
    async def reset(request: Request, chargepoint_id: str):
        if chargepoint_id in app.ctx.CHARGEPOINTS_V16 and request.json is not None:
            resetType = request.json["reset_type"]
            result = await app.ctx.CHARGEPOINTS_V16[chargepoint_id].reset(resetType)
            return json_ocpp(result)
        else:
            return json_ocpp(CSMS_MESSAGE_CODE.CHARGING_STATION_DOES_NOT_EXIST)
    ```

    Some notes:
    - Start with a comment that refers to the OCPP command name
    - The `@app.route()` decorator defines the URL of the new OCPP command. It must follow the following format: `/ocppYYY/XXX/<chargepoint_id>` (YYY could be `ocpp16` or `ocpp201`, `XXX` is the name of the OCPP command). Always the method is POST and all parameters are provided in the JSON payload, except the `chargepoint_id`, which is always defined in the URL.
    - At the beginning, the check `if chargepoint_id in app.ctx.CHARGEPOINTS_V16 and request.json is not None` (or `CHARGEPOINTS_V201`) is always performed. If successful, the parameters are extracted from `request.json` and the corresponding function that we are going to implement next is awaited.
    - Every OCPP command parameter is defined from the serializer. So, check the serializer to use the proper name of each parameter you are extracting.
    - The result is provided to `json_ocpp()`, which is a custom-made function that converts the dataclass of the response to json and then sends the HTTP reply.
    - In case we need to send Django objects to the EVCS (e.g., charging profiles), you need to first check if the Django object exists, then pass the Django object to the ChargePoint's function. If it does not exist, you should return an error (check the SetChargingProfile as example). 

5. Next, we have to extend the ChargePoint class of the `ocpp` library, in order to finally send the OCPP command to the EVCS. So, in `chargepoint/ChargePoint16.py` or `chargepoint/ChargePoint201.py`, under the "ACTIONS INITIATED BY THE CSMS" comment header, create a function for the overloaded ChargePoint class, like this:

    ```python
    # Reset
    async def reset(self, reset_type):
        request = call.ResetPayload(type = reset_type)
        return await self.call(request)
    ```

    Some notes:
    - Start with a comment that refers to the OCPP command name
    - The function must be `async`.
    - Use the function parameters from the previous steps.
    - Inside the function, we define the entire logic of the OCPP command. Note that in the end we must return the entire object (dataclass) that the `call()` function returns.
    - If a Django object is an input parameter, and you need to serialize and send it, then you need to call a function that converts that Django object to a MobilityHouse OCPP object (e.g., `chargingprofile16model_to_chargingprofile16type()`). 

6. Finally, include the new ApiView in `api/urls.py`, like so:

    ```python
    path('ocpp16/reset/', Ocpp16ResetApiView.as_view()),
    ```

    Some notes:
    - In `ocpp16/reset/`, replace `reset` with the command name
    - Replace `Ocpp16ResetApiView` with the name of the API view class defined initially.
