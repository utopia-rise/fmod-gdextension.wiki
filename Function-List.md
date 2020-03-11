Most functions are used in the exact same way than in C++ so you can refere to the official FMOD documentation in that case.
***
* GDScript: **func init(numOfChannels: int, studioFlag: int, fmodFlag: int) -> void**
* API sibling: [Studio::System::initialize](https://www.fmod.com/resources/documentation-api?version=1.10&page=content/generated/FMOD_Studio_System_Initialize.html)

***

* GDScript: **func shutdown() -> void****
	godot_fmod.shutdown()

***

*** GDScript: **func set_software_format(sampleRate: int, speakerMode: int, numRowSpeakers: int) -> void**
	godot_fmod.set_software_format(sampleRate, speakerMode, numRowSpeakers)

***

* GDScript: **func set_sound_3D_settings(dopplerScale: float, distanceFactor: float, rollOffScale: float) -> void**
	godot_fmod.set_sound_3D_settings(dopplerScale, distanceFactor, rollOffScale)
***
* GDScript: **func wait_for_all_loads() -> void**
	godot_fmod.wait_for_all_loads()
***	
* GDScript: **func get_available_drivers() -> Array**
	return godot_fmod.get_available_drivers()
***	
* GDScript: **func get_driver() -> int**
	return godot_fmod.get_driver()
***	
* GDScript: **func set_driver(id: int) -> void**
	godot_fmod.set_driver(id)
***	
* GDScript: **func get_performance_data() -> Dictionary**
	return godot_fmod.get_performance_data()
***	
* GDScript: **func set_global_parameter_by_name(parameterName: String, value: float) -> void**
	godot_fmod.set_global_parameter_by_name(parameterName, value)
***	
* GDScript: **func get_global_parameter_by_name(parameterName: String) -> float**
	return godot_fmod.get_global_parameter_by_name(parameterName)
***
* GDScript: **func set_global_parameter_by_id(idPair: Array, value: float) -> void**
	godot_fmod.set_global_parameter_by_id(idPair, value)
***		
* GDScript: **func get_global_parameter_by_id(idPair: Array) -> float**
	return godot_fmod.get_global_parameter_by_id(idPair)
***
* GDScript: **func get_global_parameter_desc_by_name(parameterName: String) -> Dictionary**
	return godot_fmod.get_global_parameter_desc_by_name(parameterName)
***
* GDScript: **func get_global_parameter_desc_by_id(idPair: Array) -> Dictionary**
	return godot_fmod.get_global_parameter_desc_by_id(idPair)
***
* GDScript: **func get_global_parameter_desc_count() -> int**
	return godot_fmod.get_global_parameter_desc_count()
***
* GDScript: **func get_global_parameter_desc_list() -> Array**
	return godot_fmod.get_global_parameter_desc_list()
***
***
###############
###LISTENERS###
###############

* GDScript: **func add_listener(index: int, object: Node) -> void**
	godot_fmod.add_listener(index, object)
***
* GDScript: **func remove_listener(index: int) -> void**
	godot_fmod.remove_listener(index)
***
* GDScript: **func set_listener_number(number: int) -> void**
	godot_fmod.set_listener_number(number)
***
* GDScript: **func get_listener_number() -> int**
	return godot_fmod.get_listener_number()
***
* GDScript: **func get_listener_weight(index: int) -> float**
	return godot_fmod.get_listener_weight(index)
***
* GDScript: **func set_listener_weight(index: int, weight: float) -> void**
	godot_fmod.set_listener_weight(index, weight)
***
* GDScript: **func get_listener_3D_attributs(index: int) -> Dictionary**
	return godot_fmod.get_listener_3D_attributs(index)
***
* GDScript: **func get_listener_2D_attributs(index: int) -> Dictionary**
	return godot_fmod.get_listener_2D_attributs(index)
***
* GDScript: **func set_listener_3D_attributs(index: int, transform: Transform) -> void**
	godot_fmod.set_listener_3D_attributs(index, transform)
***
* GDScript: **func set_listener_2D_attributs(index: int, transform: Transform2D) -> void**
	godot_fmod.set_listener_2D_attributs(index, transform)
***
* GDScript: **func set_listener_lock(index: int, is_locked: bool) -> void**
	godot_fmod.set_listener_lock(index, is_locked) 
***
* GDScript: **func get_listener_lock(index: int) -> bool:
	return godot_fmod.get_listener_lock(index)
***
* GDScript: **func get_object_attached_to_listener(index: int) -> Object:
	return godot_fmod.get_object_attached_to_listener(index)
***
***
##########
###BANK###
##########
* GDScript: **func load_bank(pathTo_bank: String, load_bankFlag: int) -> String**
	return godot_fmod.load_bank(pathTo_bank, load_bankFlag)
***
* GDScript: **func unload_bank(pathTo_bank: String) -> void**
	godot_fmod.unload_bank(pathTo_bank)
***	
* GDScript: **func get_bank_loading_state(pathTo_bank: String) -> int**
	return godot_fmod.get_bank_loading_state(pathTo_bank)
***	
* GDScript: **func get_bank_bus_count(pathTo_bank: String) -> int**
	return godot_fmod.get_bank_bus_count(pathTo_bank)
***	
* GDScript: **func get_bank_event_count(pathTo_bank: String) -> int**
	return godot_fmod.get_bank_event_count(pathTo_bank)
***	
* GDScript: **func get_bank_string_count(pathTo_bank: String) -> int**
	return godot_fmod.get_bank_string_count(pathTo_bank)
***	
* GDScript: **func get_bank_VCA_count(pathTo_bank: String) -> int**
	return godot_fmod.get_bank_VCA_count(pathTo_bank)
***	
* GDScript: **func banks_still_loading() -> bool:
	return godot_fmod.banks_still_loading()
***
***
####################
###EVENT_INSTANCE###
####################
* GDScript: **func play_one_shot(event_path: String, object) -> void**
	godot_fmod.play_one_shot(event_path, object)
***
* GDScript: **func play_one_shot_with_params(event_path: String, object, params: Dictionary) -> void**
	godot_fmod.play_one_shot_with_params(event_path, object, params)
***
* GDScript: **func play_one_shot_attached(event_path: String, object) -> void**
	godot_fmod.play_one_shot_attached(event_path, object)
***
* GDScript: **func play_one_shot_attached_with_params(event_path: String, object: Object, params: Dictionary) -> void**
	godot_fmod.play_one_shot_attached_with_params(event_path, object, params)
***
* GDScript: **func create_event_instance(event_path: String) -> int**
	return godot_fmod.create_event_instance(event_path)
***
* GDScript: **func start_event(instanceId: int) -> void**
	godot_fmod.start_event(instanceId)
***
* GDScript: **func stop_event(instanceId: int, stopMode: int) -> void**
	godot_fmod.stop_event(instanceId, stopMode)
***
* GDScript: **func release_event(instanceId: int) -> void**
	godot_fmod.release_event(instanceId)
***
* GDScript: **func get_event_volume(instanceId: int) -> float**
	return godot_fmod.get_event_volume(instanceId);
***
* GDScript: **func set_event_volume(instanceId: int, volume: float) -> void**
	godot_fmod.set_event_volume(instanceId, volume)
***
* GDScript: **func get_event_paused(instanceId: int) -> bool:
	return godot_fmod.get_event_paused(instanceId)
***
* GDScript: **func set_event_paused(instanceId: int, paused: bool) -> void**
	godot_fmod.set_event_paused(instanceId, paused)
***
* GDScript: **func get_event_pitch(instanceId: int) -> float**
	return godot_fmod.get_event_pitch(instanceId);
***
* GDScript: **func set_event_pitch(instanceId: int, pitch: float) -> void**
	godot_fmod.set_event_pitch(instanceId, pitch)
***
* GDScript: **func attach_instance_to_node(instanceId: int, object: Object) -> void**
	godot_fmod.attach_instance_to_node(instanceId, object)
***
* GDScript: **func detach_instance_from_node(instanceId: int) -> void**
	godot_fmod.detach_instance_from_node(instanceId)
***
* GDScript: **func get_object_attached_to_instance(instanceId: int) -> Object:
	return godot_fmod.get_object_attached_to_instance(instanceId)
***
* GDScript: **func get_event_parameter_by_name(instanceId: int, parameterName: String) -> float**
	return godot_fmod.get_event_parameter_by_name(instanceId, parameterName)
***	
* GDScript: **func set_event_parameter_by_name(instanceId: int, parameterName: String, value: float) -> void**
	godot_fmod.set_event_parameter_by_name(instanceId, parameterName, value)
***
* GDScript: **func get_event_parameter_by_id(instanceId: int, idPair: Array) -> float**
	return godot_fmod.get_event_parameter_by_id(instanceId, idPair)
***
* GDScript: **func set_event_parameter_by_id(instanceId: int, idPair: Array, value: float) -> void**
	godot_fmod.set_event_parameter_by_id(instanceId, idPair, value)
***	
* GDScript: **func trigger_event_cue(instanceId: int) -> void**
	godot_fmod.trigger_event_cue(instanceId)
***	
* GDScript: **func get_event_playback_state(instanceId: int) -> int**
	return godot_fmod.get_event_playback_state(instanceId)
***	
* GDScript: **func get_event_timeline_position(instanceId: int) -> int**
	return godot_fmod.get_event_timeline_position(instanceId)
***	
* GDScript: **func set_event_timeline_position(instanceId: int, position: int) -> void**
	godot_fmod.set_event_timeline_position(instanceId, position)
***	
* GDScript: **func get_event_reverb_level(instanceId: int,index: int) -> float**
	return godot_fmod.get_event_reverb_level(instanceId, index)
***	
* GDScript: **func set_event_reverb_level(instanceId: int, index: int, level: float) -> void**
	godot_fmod.set_event_reverb_level(instanceId, index, level)
***	
* GDScript: **func is_event_virtual(instanceId: int) -> bool:
	return godot_fmod.is_event_virtual(instanceId)
***
* GDScript: **func set_event_listener_mask(instanceId: int, mask: int) -> void**
	godot_fmod.set_event_listener_mask(instanceId, mask)
***
* GDScript: **func get_event_listener_mask(instanceId: int) -> int**
	return godot_fmod.get_event_listener_mask(instanceId)
***
* GDScript: **func set_event_2d_attributes(instanceId: int, pos: Transform2D) -> void**
	godot_fmod.set_event_2d_attributes(instanceId, pos)
***
* GDScript: **func get_event_2d_attributes(instanceId: int) -> Dictionary**
	return godot_fmod.get_event_2d_attributes(instanceId)
***
* GDScript: **func set_event_3d_attributes(instanceId: int, transf: Transform) -> void**
	godot_fmod.set_event_3d_attributes(instanceId, transf)
***
* GDScript: **func get_event_3d_attributes(instanceId: int) -> Dictionary**
	return godot_fmod.get_event_3d_attributes(instanceId)
***	
* GDScript: **func pause_all_events(pause: bool) -> void**
	godot_fmod.pause_all_events(pause)
***	
* GDScript: **func mute_all_events() -> void**
	godot_fmod.mute_all_events()
***	
* GDScript: **func unmute_all_events() -> void**
	godot_fmod.unmute_all_events()
***	
* GDScript: **func set_callback(instanceId: int, callbackMask: int) -> void**
	godot_fmod.set_callback(instanceId, callbackMask)
***
***
###########
###SOUND###
###########
* GDScript: **func load_file_as_sound(path: String) -> void**
	godot_fmod.load_file_as_sound(path)
***	
* GDScript: **func load_file_as_music(path: String) -> void**
	godot_fmod.load_file_as_music(path)
***	
* GDScript: **func unload_file(path: String) -> void**
	godot_fmod.unload_file(path)
***
* GDScript: **func create_sound_instance(path: String) -> int**
	return godot_fmod.create_sound_instance(path)
***
* GDScript: **func check_sound_instance(instanceId: int) -> bool:
	return godot_fmod.check_sound_instance(instanceId)
***
* GDScript: **func release_sound(instanceId: int) -> void**
	godot_fmod.release_sound(instanceId)
***	
* GDScript: **func play_sound(instanceId: int) -> void**
	godot_fmod.play_sound(instanceId)
***
* GDScript: **func stop_sound(instanceId: int) -> void**
	godot_fmod.stop_sound(instanceId)
***
* GDScript: **func set_sound_paused(instanceId: int, paused: bool) -> void**
	godot_fmod.set_sound_paused(instanceId, paused)
***
* GDScript: **func set_sound_volume(instanceId: int, volume: float) -> void**
	godot_fmod.set_sound_volume(instanceId, volume)
***
* GDScript: **func set_sound_pitch(instanceId: int, pitch: float) -> void**
	godot_fmod.set_sound_pitch(instanceId, pitch)
***	
* GDScript: **func get_sound_volume(instanceId: int) -> float**
	return godot_fmod.get_sound_volume(instanceId)
***	
* GDScript: **func get_sound_pitch(instanceId: int) -> float**
	return godot_fmod.get_sound_pitch(instanceId)
***	
* GDScript: **func is_sound_playing(instanceId: int) -> bool:
	return godot_fmod.is_sound_playing(instanceId)
***
***
#######################
###EVENT_DESCRIPTION###
#######################
* GDScript: **func check_event_path(event_path: String) -> bool:
	return godot_fmod.check_event_path(event_path)
***
* GDScript: **func desc_get_length(event_path: String) -> int**
	return godot_fmod.desc_get_length(event_path)
***	
* GDScript: **func desc_get_instance_list(event_path: String) -> Array**
	return godot_fmod.desc_get_instance_list(event_path)
***
* GDScript: **func desc_get_instance_count(event_path: String) -> int**	
	return godot_fmod.desc_get_instance_count(event_path)
***
* GDScript: **func desc_release_all_instances(event_path: String) -> void**
	godot_fmod.desc_release_all_instances(event_path)
***
* GDScript: **func desc_load_sample_data(event_path: String) -> void**
	godot_fmod.desc_load_sample_data(event_path)
***
* GDScript: **func desc_unload_sample_data(event_path: String) -> void**
	godot_fmod.desc_unload_sample_data(event_path)
***
* GDScript: **func desc_get_sample_loading_state(event_path: String) -> int**
	return godot_fmod.desc_get_sample_loading_state(event_path)
***
* GDScript: **func desc_is_3d(event_path: String) -> bool:
	return godot_fmod.desc_is_3d(event_path)
***
* GDScript: **func desc_is_one_shot(event_path: String) -> bool:
	return godot_fmod.desc_is_one_shot(event_path)
***
* GDScript: **func desc_is_snapshot(event_path: String) -> bool:
	return godot_fmod.desc_is_snapshot(event_path)
***
* GDScript: **func desc_is_stream(event_path: String) -> bool:
	return godot_fmod.desc_is_stream(event_path)
***
* GDScript: **func desc_has_cue(event_path: String) -> bool:
	return godot_fmod.desc_has_cue(event_path)
***
* GDScript: **func desc_get_maximum_distance(event_path: String) -> float**
	return godot_fmod.desc_get_maximum_distance(event_path)
***
* GDScript: **func desc_get_minimum_distance(event_path: String) -> float**
	return godot_fmod.desc_get_minimum_distance(event_path)
***
* GDScript: **func desc_get_sound_size(event_path: String) -> float**
	return godot_fmod.desc_get_sound_size(event_path)
***
* GDScript: **func desc_get_parameter_description_by_name(event_path: String) -> Dictionary**
	return godot_fmod.desc_get_parameter_description_by_name(event_path)
***
* GDScript: **func desc_get_parameter_description_by_id(event_path: String) -> Dictionary**
	return godot_fmod.desc_get_parameter_description_by_id(event_path)
***
* GDScript: **func desc_get_parameter_description_count(event_path: String) -> int**
	return godot_fmod.desc_get_parameter_description_count(event_path)
***
* GDScript: **func desc_get_parameter_description_by_index(event_path: String) -> Dictionary**
	return godot_fmod.desc_get_parameter_description_by_index(event_path)
***
* GDScript: **func desc_get_user_property(event_path: String) -> Dictionary**
	return godot_fmod.desc_get_user_property(event_path)
***
* GDScript: **func desc_get_user_property_count(event_path: String) -> int**
	return godot_fmod.desc_get_user_property_count(event_path)
***
* GDScript: **func desc_user_property_by_index(event_path: String) -> Dictionary**
	return godot_fmod.desc_user_property_by_index(event_path)
***
***
###########
###_VCA#####
###########
* GDScript: **func check_VCA_path(_VCA_path: String) -> bool:
	return godot_fmod.check_VCA_path(_VCA_path)
***	
* GDScript: **func get_VCA_volume(_VCA_path: String) -> float**
	return godot_fmod.get_VCA_volume(_VCA_path)
***	
* GDScript: **func set_VCA_volume(_VCA_path: String, volume: float) -> void**
	godot_fmod.set_VCA_volume(_VCA_path, volume)
***
***
#########
###BUS###
#########
* GDScript: **func check_bus_path(bus_path: String) -> bool:
	return godot_fmod.check_bus_path(bus_path)
***	
* GDScript: **func get_bus_mute(bus_path: String) -> bool:
	return godot_fmod.get_bus_mute(bus_path)
***	
* GDScript: **func get_bus_paused(bus_path: String) -> bool:
	return godot_fmod.get_bus_paused(bus_path)
***	
* GDScript: **func get_bus_volume(bus_path: String) -> float**
	return godot_fmod.get_bus_volume(bus_path)
***	
* GDScript: **func set_bus_mute(bus_path: String, mute: bool) -> void**
	godot_fmod.set_bus_mute(bus_path, mute)
***	
* GDScript: **func set_bus_paused(bus_path: String, paused: bool) -> void**
	godot_fmod.set_bus_paused(bus_path, paused)
***	
* GDScript: **func set_bus_volume(bus_path: String, volume: float) -> void**
	godot_fmod.set_bus_volume(bus_path, volume)
***	
* GDScript: **func stop_all_bus_events(bus_path: String, stopMode: int) -> void**
	godot_fmod.stop_all_bus_events(bus_path, stopMode)