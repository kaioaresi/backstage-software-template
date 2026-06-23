# Golang Application Template

## Overview

This is a Backstage software template designed to bootstrap a new Golang application. It provides a basic structure for your service, including initial setup for documentation and automatic registration in the Backstage catalog.

This template is based on the `backstage-software-template` and is configured to create a Golang service.

## How it Works

When you use this template from your Backstage instance, it will perform the following steps:
1.  Fetch the skeleton of a basic Golang application.
2.  Ask for the parameters below to customize the component.
3.  Create a new repository in GitHub with your new service's code.
4.  Register the new component in the Backstage catalog.

## Input Parameters

The template requires the following parameters during the creation process:

| Parameter      | Title          | Description                                        |
|----------------|----------------|----------------------------------------------------|
| `component_id` | Component Name | The unique name of the new component (e.g., `my-go-app`). |
| `description`  | Description    | A short description for the new component.         |
| `owner`        | Owner          | The team that will own the new component.          |

## What's Included?

After the template is executed, you will have a new GitHub repository containing:

- A basic Golang application structure.
- A `catalog-info.yaml` file for Backstage integration.
- An initial `mkdocs.yml` and `docs/index.md` for documentation.