<form [formGroup]="seloForm" (ngSubmit)="salvarEdicao()">
  
  <!-- Campo Nome -->
  <div>
    <label for="nome">Nome:</label>
    <input id="nome" type="text" formControlName="nome">
    <!-- Mensagem de Erro para Nome -->
    <div *ngIf="seloForm.get('nome')?.touched && seloForm.get('nome')?.errors?.['required']">
      O campo Nome é obrigatório.
    </div>
  </div>
  
  <!-- Campo Pontuação Inicial -->
  <div>
    <label for="pontuacaoInicial">Pontuação Inicial:</label>
    <input id="pontuacaoInicial" type="number" formControlName="pontuacaoInicial">
    <!-- Mensagem de Erro para Pontuação Inicial -->
    <div *ngIf="seloForm.get('pontuacaoInicial')?.touched && seloForm.get('pontuacaoInicial')?.errors?.['required']">
      O campo Pontuação Inicial é obrigatório.
    </div>
  </div>
  
  <!-- Campo Pontuação Final -->
  <div>
    <label for="pontuacaoFinal">Pontuação Final:</label>
    <input id="pontuacaoFinal" type="number" formControlName="pontuacaoFinal">
    <!-- Mensagem de Erro para Pontuação Final -->
    <div *ngIf="seloForm.get('pontuacaoFinal')?.touched && seloForm.get('pontuacaoFinal')?.errors?.['required']">
      O campo Pontuação Final é obrigatório.
    </div>
  </div>
  
  <!-- Botões e demais elementos do formulário -->
  <button type="submit">Salvar</button>
</form>
