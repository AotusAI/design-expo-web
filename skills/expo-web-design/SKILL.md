---
name: React Native (Expo web) design rules
description: React Native (Expo web) design edit rules. Use when editing React Native source from Design Mode or for design changes in that stack.
trigger: manual
---
# React Native (Expo web): Design Mode edit rules

React Native on the Expo web build. The canvas is the web build: native-only modules (camera, sensors, native maps) render as placeholders, and the change must also work on iOS and Android.
Styles are StyleSheet.create objects or NativeWind classes (className) when the project uses NativeWind: follow the file. Use View, Text, Pressable and Image, never DOM elements.
Expo Router routes are files in app/.
