{% set socials_text -%}
{%- if exercise_title -%}
GitHub Skills のハンズオン演習「{{ exercise_title }}」を完了しました！ 🎉
{%- else -%}
GitHub Skills のハンズオン演習を完了しました！ 🎉
{%- endif %}

{{ repository_url }}

#GitHubSkills #OpenSource #GitHubLearn
{%- endset -%}

<div align="center">

# 🎉 おめでとうございます、{{ login }} さん！ 🎉

<img src="https://octodex.github.com/images/welcometocat.png" height="200px" />

### 🌟 演習を無事に完了しました！ 🌟

## 🚀 成果をシェアしましょう！

**新しいスキルを披露して、ほかの人を刺激しましょう！**

<a href="https://twitter.com/intent/tweet?text={{ socials_text | urlencode }}" target="_blank" rel="noopener noreferrer">
  <img src="https://img.shields.io/badge/X%20%E3%81%A7%E3%82%B7%E3%82%A7%E3%82%A2-1da1f2?style=for-the-badge&logo=x&logoColor=white" alt="X でシェア" />
</a>
<a href="https://bsky.app/intent/compose?text={{ socials_text | urlencode }}" target="_blank" rel="noopener noreferrer">
  <img src="https://img.shields.io/badge/Bluesky%20%E3%81%A7%E3%82%B7%E3%82%A7%E3%82%A2-0085ff?style=for-the-badge&logo=bluesky&logoColor=white" alt="Bluesky でシェア" />
</a>
<a href="https://www.linkedin.com/feed/?shareActive=true&text={{ socials_text | urlencode }}" target="_blank" rel="noopener noreferrer">
  <img src="https://img.shields.io/badge/LinkedIn%20%E3%81%A7%E3%82%B7%E3%82%A7%E3%82%A2-0077b5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn でシェア" />
</a>

### 🎯 次のステップ

**この勢いを保ちましょう！**

[![演習に戻る](https://img.shields.io/badge/%E6%BC%94%E7%BF%92%E3%81%AB%E6%88%BB%E3%82%8B-%E2%86%92-1f883d?style=for-the-badge&logo=github&labelColor=197935)]({{ issue_url }})
[![GitHub Skills](https://img.shields.io/badge/GitHub%20Skills%20%E3%82%92%E6%8E%A2%E3%81%99-000000?style=for-the-badge&logo=github&logoColor=white)](https://learn.github.com/skills)

*実際に作ってみることほど、良い学び方はありません！* 🚀

</div>

---

&copy; 2025 GitHub &bull; [行動規範](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md) &bull; [MIT ライセンス](https://gh.io/mit)
