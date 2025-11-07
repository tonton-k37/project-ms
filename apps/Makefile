# bff

SHELL := /usr/bin/env bash

GRADLEW := ./gradlew
ifeq ($(OS),Windows_NT)
	GRADLEW := bash ./gradlew
endif

bff.up:
	@echo "Running BFF..."
	cd bff && exec $(GRADLEW) bootRun


bff.health-check:
	@echo "checking bff"
	curl "http://localhost:8081/health"

keycloak.health-check:
	@echo "checking keycloak"
	curl "http://localhost:9000/health"

up:
	@echo "run all apps"
	docker-compose up -d
	$(MAKE) bff.up
