# Consultório Odontológico Dra. Renata Lafayette

Cópia independente do sistema odontológico do Consultório KM, com landing page e portal preparados para a identidade da Dra. Renata Lafayette. O projeto da Kamila permanece em outro repositório e não é alterado por esta cópia.

## Identidade pública

- Consultório: Praça da Bandeira, 08, 1º andar, Centro, Sertânia/PE.
- Agendamento: [(87) 99958-3799](https://wa.me/5587999583799).
- Instagram: [@dra_renatalafayette](https://www.instagram.com/dra_renatalafayette/).

## Supabase separado

Configure `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY` com o projeto Supabase da Renata. A cópia não possui URL ou chave padrão da Kamila. Aplique as migrações em `supabase/migrations` e cadastre os profissionais da nova clínica no Auth do projeto separado.

Não foram copiados pacientes, agenda, prontuários, orçamentos, serviços ou financeiro.

## Desenvolvimento

```bash
pnpm install
pnpm build
pnpm start
```

O site publicado usa `dist/` como saída estática. O acesso profissional fica pronto para ativação assim que as variáveis do Supabase da Renata forem cadastradas na Vercel.
