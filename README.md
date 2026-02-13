# Craft Agent Skills

A collection of custom skills for Craft Agent to enhance your development workflow.

## Available Skills

### 📱 React Native UI

Expert React Native development with TypeScript, NativeWind (Tailwind CSS), and Shadcn UI components.

**Triggers:** `react native`, `rn`, `mobile ui`, `nativewind`, `shadcn`

**Features:**
- TypeScript-first approach with proper typing
- NativeWind (Tailwind CSS) for styling
- Shadcn UI component patterns adapted for React Native
- Accessibility best practices
- Performance optimization guidelines
- Modern React patterns (hooks, functional components)

## Installation

### Option 1: Clone the Entire Repository

```bash
cd ~/.craft-agent/workspaces/[your-workspace]/skills/
git clone https://github.com/nandanosql/skills.git .
```

### Option 2: Install Individual Skills

1. Navigate to your workspace skills directory:
```bash
cd ~/.craft-agent/workspaces/[your-workspace]/skills/
```

2. Create the skill folder and download the SKILL.md file:
```bash
mkdir -p react-native-ui
curl -o react-native-ui/SKILL.md https://raw.githubusercontent.com/nandanosql/skills/main/react-native-ui/SKILL.md
```

### Option 3: Manual Installation

1. Create a folder in your workspace: `~/.craft-agent/workspaces/[your-workspace]/skills/react-native-ui/`
2. Copy the `SKILL.md` file from this repository into that folder
3. The skill will automatically be available in your Craft Agent workspace

## Verifying Installation

After installation, you can verify the skill is working by:
1. Mentioning one of the trigger words in your conversation
2. The skill should activate and guide the AI's responses

## Contributing

Feel free to submit pull requests with new skills or improvements to existing ones!

## Skill Structure

Each skill should follow this structure:
```
skill-name/
  └── SKILL.md
```

The `SKILL.md` file should contain:
- YAML frontmatter with `name`, `description`, `triggers`, and optional `icon`
- Markdown content with instructions and guidelines

## License

MIT
