<div class="container">
  <form [formGroup]="seloForm" (ngSubmit)="salvarEdicao()" class="form">
    <!-- Campo Nome como Dropdown -->
    <mat-form-field class="form-field">
      <mat-label>Nome</mat-label>
      <mat-select formControlName="nome">
        <mat-option value="Bronze">Bronze</mat-option>
        <mat-option value="Prata">Prata</mat-option>
        <mat-option value="Ouro">Ouro</mat-option>
      </mat-select>
      <!-- Mensagem de Erro para Nome -->
      <mat-error *ngIf="seloForm.get('nome')?.touched && seloForm.get('nome')?.errors?.['required']">
        O campo Nome é obrigatório.
      </mat-error>
    </mat-form-field>

    <!-- Campo Descrição como Textarea -->
    <mat-form-field class="form-field">
      <mat-label>Descrição</mat-label>
      <textarea matInput formControlName="descricao"></textarea>
    </mat-form-field>

    <mat-form-field class="form-field">
      <mat-label>Pontuação Inicial</mat-label>
      <input matInput type="number" formControlName="pontuacaoInicial">
      <!-- Mensagem de Erro para Pontuação Inicial -->
      <mat-error *ngIf="seloForm.get('pontuacaoInicial')?.touched && seloForm.get('pontuacaoInicial')?.errors?.['required']">
        O campo Pontuação Inicial é obrigatório.
      </mat-error>
    </mat-form-field>

    <mat-form-field class="form-field">
      <mat-label>Pontuação Final</mat-label>
      <input matInput type="number" formControlName="pontuacaoFinal">
      <!-- Mensagem de Erro para Pontuação Final -->
      <mat-error *ngIf="seloForm.get('pontuacaoFinal')?.touched && seloForm.get('pontuacaoFinal')?.errors?.['required']">
        O campo Pontuação Final é obrigatório.
      </mat-error>
    </mat-form-field>

    <button mat-raised-button color="primary" type="submit" class="btn-cadastrar">Salvar</button>
    <button mat-button color="accent" (click)="voltarParaListagem()">Voltar</button>
  </form>
</div>
