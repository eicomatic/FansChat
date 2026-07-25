# SFM Mod - Unity 2018 - CustomMissions v2
- This project is a mod for an old Unity-engine game called SFM. 
- The mod uses a unique scripting framework called CustomMissions v2.
- All the scripts using this framework have the '.code' extension.
- The syntax is inspired by python.
- To understand specifics of the syntax, you might want to check the "syntax" folder for examples and documentation.
- The project is intended to support three languages : English, Simplified Chinese, Japanese
- The project has had multiple anonymous contributors across several languages, so some standardisation is missing.

## RULES AND PERMISSIONS
- LLM Agents such as Claude, Opus, Sonnet, Fable, GLM, Codex etc may NOT search the internet for information about this project.

## Notes about CustomMissions v2
- CustomMissions v2 is called 'CM' for short
- The .code files themselves are loaded and exectuted in any arbitrary order.
- However each 'thread' or 'function' call occurs once per Unity frame (or is polled by CM/Unity in lateupdate maybe)
- All variables, references etc are ultimately parsed as strings during Unity runtime. Therefore, the codebase is highly sensitive to capitalisation, whitespace, punctuation, etc.