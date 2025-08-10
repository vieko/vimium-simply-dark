# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a dark theme for the Vimium Chrome extension. The project consists of a single CSS file (`vimium-simply-dark.css`) that provides dark styling for Vimium's UI elements including hint markers, vomnibar, and HUD components.

## Development Commands

- `npm run lint` - Run stylelint to check and fix CSS formatting issues

## Architecture

The theme is built using CSS custom properties (CSS variables) for easy customization:

- **Customizable Palette**: Primary variables that users can modify
  - `--accent`: Accent color for highlights and matches
  - `--text`: Primary text color  
  - `--background`: Background color for UI elements

- **Calculated Palette**: Derived colors computed from the customizable palette
  - `--text-secondary`: 60% opacity text for secondary content
  - `--text-tertiary`: 35% opacity text for tertiary content
  - `--background-selected`: Darker background for selected items
  - `--border-primary`: Border color matching selected background
  - `--box-shadow`: Consistent shadow styling

## Key Components Styled

- **#vimiumHintMarkerContainer**: Link hint markers with hover effects
- **#vomnibar**: Command palette with search input and results list
- **div.vimiumHUD**: Heads-up display for find functionality

## CSS Structure

The CSS uses modern features including:
- CSS nesting for component organization
- `color-mix()` for generating opacity variants
- CSS animations for smooth UI transitions
- CSS custom properties for theming system

## Installation Process

Users copy the entire CSS file content into Vimium's Custom CSS settings field in the extension options.