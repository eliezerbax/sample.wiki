import { Component, OnInit } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { Selo } from '../models/selo';
import { SelosService } from '../selos.service';

@Component({
  selector: 'app-selo-form',
  templateUrl: './selo-form.component.html',
  styleUrls: ['./selo-form.component.scss']
})
export class SeloFormComponent implements OnInit {
  seloForm!: FormGroup;
  seloId: number | null = null;

  constructor(
    private route: ActivatedRoute, 
    private router: Router, 
    private selosService: SelosService, 
    private formBuilder: FormBuilder
  ) {}

  ngOnInit(): void {
    this.seloForm = this.formBuilder.group({
      nome: ['', Validators.required],
      descricao: [''],
      pontuacaoInicial: ['', Validators.required],
      pontuacaoFinal: ['', Validators.required]
    });

    this.seloId = this.route.snapshot.params['id'];
    if (this.seloId) {
      this.selosService.getSeloById(this.seloId).subscribe((selo) => {
        if (selo) {
          this.seloForm.patchValue(selo);
        }
      });
    }
  }

  onSubmit(): void {
    if (this.seloForm.valid) {
      const seloFormData = this.seloForm.value;

      this.selosService.createSelo(seloFormData as Selo).subscribe(() => {
        this.router.navigate(['/lista-selo']);
      });
     
    } else {
      console.log('Formulário inválido');
    }
  }

  voltarParaListagem() {
    this.router.navigate(['/lista-selo']);
  }
}
