# Naukri Profile Tuner

Claude Code skills that review a Naukri.com profile the way an experienced recruiter would, then rewrite each editable section using facts from your resume.

| Command | What it does |
|---|---|
| `/naukri-profile-tuner` | Reads every profile section, compares it with your resume, and drafts clearer text |
| `/naukri-profile-tuner-scheduler` | Repeats the check every Monday, Wednesday and Thursday at 10:00 AM local time |

- **Nothing is saved to Naukri without your approval**, including on scheduled runs.
- **Nothing is invented.** Missing facts are asked for, not guessed.

## Install

```bash
git clone https://github.com/tanvesh-patil/naukri-profile-tuner.git
mkdir -p ~/.claude/skills
cp -r naukri-profile-tuner/.claude/skills/* ~/.claude/skills/
```

The commands are then available in all your projects. To try them without installing, open Claude Code inside the cloned folder.

## Use

```text
/naukri-profile-tuner <your Naukri profile URL> <path to your resume>
```

You can also paste the resume text. To let Claude read and update the live profile, use a session with a browser tool and sign in to Naukri yourself. Without one, paste your profile text and copy the drafts back by hand.

For the scheduler, run `/naukri-profile-tuner-scheduler` in a local session of the Claude desktop app. The app must be open and the computer awake at the scheduled time. Later, add `status`, `pause`, `resume`, `change` or `stop` after the command.

## Privacy

The scheduler keeps its settings and drafts in `~/naukri-profile-tuner-data/` on your computer. Do not commit that folder or your resume. Never give Claude your password or OTP.

## Limits

- More recruiter views are the goal, not a guarantee. Naukri does not publish how it ranks profiles.
- Check [Naukri's terms](https://www.naukri.com/termsconditions) before letting any tool edit your profile.
- This is an independent project, not affiliated with Naukri.com or Anthropic.

## License

[MIT](LICENSE)
